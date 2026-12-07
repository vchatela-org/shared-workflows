# Shared workflows

| Workflow | What it does |
|---|---|
| [`docker-build-push-harbor.yml`](#reusable-workflow-docker-build-push--scan-harbor) | Builds an image, pushes it to Harbor with OCI labels, gates on Harbor's vulnerability scan |
| [`docker-build-push-ghcr.yml`](#reusable-workflow-docker-build--push-ghcr) | Builds an image, pushes it to GHCR on a GitHub-hosted runner, gates on Trivy |
| [`release-please.yml`](#reusable-workflow-release-pr-release-please) | Keeps a release PR open; merging it tags, publishes the GitHub Release and starts the image builds |
| [`pr-title.yml`](#pr-title-check-pr-titleyml) | Fails a PR whose title is not a conventional commit (on a squash merge it is the release-note line) |

Together they put a version's release notes in front of whoever bumps it: Renovate and
Dependabot read the image's `org.opencontainers.image.source` label to find the repository,
then show the GitHub Release notes of every version the bump skips. For a private
repository, the bot's token must be able to read it (Renovate here runs with a user token
that can).

# Reusable Workflow: Docker Build, Push & Scan (Harbor)

## Setup

This reusable workflow should live in a **dedicated shared repository**, e.g.:

```
vchatela-org/shared-workflows
└── .github/
    └── workflows/
        └── docker-build-push-harbor.yml   ← this file
```

1. Create the repo `vchatela-org/shared-workflows`
2. Copy `docker-build-push-harbor.yml` into `.github/workflows/`
3. Make the repo accessible to your other repos:
   - **Private org repos**: Go to the shared repo → Settings → Actions → General → "Access" → Allow access from other repos in the org
   - Or make the shared repo `internal` visibility

## Usage (in any consuming repo)

Create `.github/workflows/docker-build-push.yml`:

```yaml
name: Build and Push Docker Image to Harbor

on:
  push:
    branches: [ 'main' ]
    tags: [ 'v*' ]
  workflow_dispatch:   # lets release-please.yml start it on a release tag

jobs:
  docker-build-push-scan:
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-harbor.yml@v1
    with:
      harbor_registry: ${{ vars.HARBOR_REGISTRY }}
      harbor_project: ${{ vars.HARBOR_PROJECT }}
      harbor_image: ${{ vars.HARBOR_IMAGE }}
    secrets:
      harbor_username: ${{ secrets.HARBOR_USERNAME }}
      harbor_password: ${{ secrets.HARBOR_PASSWORD }}
```

## Versioning

Pin to a tag rather than `@main`, so a change here can never break a consuming
repo's build without you choosing to take it.

| Ref | Moves? | Use when |
|---|---|---|
| `@v1` | Yes — follows the latest `v1.x.y` | **Recommended.** Bugfixes and backwards-compatible features arrive automatically. |
| `@v1.0.0` | No | You need a fully reproducible build and will bump manually. |
| `@main` | Yes — every push | Testing an unreleased change only. Not for production. |
| `@<commit SHA> # v1.x.y` | No | Immutable pin, for repositories that pin every action. Dependabot's `github-actions` ecosystem moves it to the next release's commit and rewrites the comment. |

To pin by SHA, take the commit a release tag points to,
`git ls-remote https://github.com/vchatela-org/shared-workflows 'refs/tags/v1.x.y^{}'` (release
tags are annotated: the `^{}` line is the commit, not the tag object), and write
`uses: vchatela-org/shared-workflows/.github/workflows/<file>.yml@<sha> # v1.x.y`. The comment
names the exact release tag, not `v1`, so Dependabot can tell which release the pin is.

Releases follow [semantic versioning](https://semver.org/):

- **Patch** (`v1.0.1`) — bugfixes, no interface change.
- **Minor** (`v1.1.0`) — new optional inputs or outputs; existing callers keep working.
- **Major** (`v2.0.0`) — a breaking change, such as a removed/renamed input, a new
  required input, or a changed default that alters behaviour. A new `v2` tag is
  published and `v1` stops moving, so `@v1` callers are unaffected until they opt in.

### Cutting a release

```bash
git tag -a v1.1.0 -m "Add <thing>"      # immutable release tag
git tag -f -a v1 -m "v1 -> v1.1.0"      # move the floating major tag
git push origin v1.1.0
git push origin v1 --force              # required: v1 is a moving ref
```

## Image labels

Every image carries the OCI labels of [docker/metadata-action](https://github.com/docker/metadata-action):
`org.opencontainers.image.source` (the repository URL), `revision` (the commit), `version` (the tag,
or `dev`), `created`, `title`, `url`, and `description` and `licenses` when the repository has them
(an empty one is dropped, so it never blanks the Dockerfile's or the base image's). Nothing to
configure. The source label is what lets Renovate and Dependabot link a Harbor image to its
repository's release notes.

## Docker Hub rate limits

Docker Hub limits anonymous pulls per source IP (100 manifest requests per 6 hours). Every
build in the homelab shares one public IP, so a burst resolves base images into `429 Too Many
Requests` and the release image is never published. BuildKit therefore resolves `docker.io`
through a **Harbor proxy-cache project**: `python:3.14-alpine` is requested as
`<harbor_registry>/dockerhub-proxy/library/python:3.14-alpine`, which Harbor serves from its
cache or fetches once on its own IP. The BuildKit image the driver pulls is fetched from the
same project (`moby/buildkit:buildx-stable-1` through the driver's `image` option), so a build
makes no anonymous Docker Hub request at all. The `docker` driver is excluded: it uses the
Docker daemon's embedded BuildKit, which ignores both settings.

Requirements:

- The project named by `dockerhub_mirror_project` (default `dockerhub-proxy`) must exist on
  `harbor_registry` as a **public** proxy-cache project with a Docker Hub registry endpoint;
  otherwise BuildKit's mirror fails and the build cannot resolve base images. Pass
  `dockerhub_mirror_project: ""` to disable the mirror (e.g. while the project is missing, or
  to roll back) without editing this workflow.
- The workflow logs in to Harbor with the caller's robot account, but the mirror is pulled
  anonymously: the proxy-cache project has to be public.

To (re)create the project on a Harbor instance, as admin:

```bash
HARBOR=https://harbor.example.com
# registry endpoint (type docker-hub, anonymous: public images only). Harbor's
# docker-hub adapter expects the Hub URL, not registry-1.docker.io.
curl -fsS -u "admin:$HARBOR_ADMIN_PASSWORD" -X POST "$HARBOR/api/v2.0/registries" \
  -H 'Content-Type: application/json' \
  -d '{"name":"dockerhub","description":"Docker Hub pull-through cache","type":"docker-hub","url":"https://hub.docker.com","insecure":false}'
REG_ID=$(curl -fsS -u "admin:$HARBOR_ADMIN_PASSWORD" \
  "$HARBOR/api/v2.0/registries?q=name=dockerhub" | jq -r '.[0].id')
# public proxy-cache project (metadata values are strings; -1 = no bandwidth limit)
curl -fsS -u "admin:$HARBOR_ADMIN_PASSWORD" -X POST "$HARBOR/api/v2.0/projects" \
  -H 'Content-Type: application/json' \
  -d "{\"project_name\":\"dockerhub-proxy\",\"registry_id\":$REG_ID,\"metadata\":{\"public\":\"true\",\"proxy_speed_kb\":\"-1\"}}"
```

Check it with `docker manifest inspect harbor.example.com/dockerhub-proxy/library/python:3.15-alpine`
(and `.../library/node:26-alpine`). Harbor also returns the project with
`curl -u admin:$HARBOR_ADMIN_PASSWORD $HARBOR/api/v2.0/projects/dockerhub-proxy`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `harbor_registry` | Yes | — | Harbor registry host |
| `harbor_project` | Yes | — | Harbor project name |
| `harbor_image` | Yes | — | Image name |
| `runs_on` | No | `arc-builder` | Runner label: the DinD build/publish scale set |
| `dockerfile` | No | `.` | Docker build context path |
| `file` | No | *(empty: `<context>/Dockerfile`)* | Dockerfile path from the repository root, for a second image built from the same context (BuildKit also reads `<file>.dockerignore` next to it) |
| `buildx_driver` | No | `docker-container` | Buildx driver (runs BuildKit inside the runner pod) |
| `buildx_driver_opts` | No | *(empty)* | Buildx driver options; the `kubernetes` driver needs `namespace=buildkit`, `replicas=1`, `rootless=true` |
| `cache` | No | `true` | Reuse BuildKit layers from a registry cache in Harbor, `<image>-buildcache:<ISO week>` (e.g. `ledger-buildcache:2026-w50`). Its own repository, so Harbor's retention never counts it against the release tags; a new tag each week, so the first build of a week starts cold and picks up distro patches. A cache push error never fails the build. Not with the `docker` driver |
| `scan_runs_on` | No | *(empty: `arc-runner-set` when `runs_on` is `arc-builder`, else `runs_on`)* | Runner label for the scan job, which only calls Harbor's API and so stays off the one-slot builder |
| `dockerhub_mirror_project` | No | `dockerhub-proxy` | Public Harbor proxy-cache project used as the `docker.io` registry mirror (see below); empty disables the mirror |
| `scan_enabled` | No | `true` | Enable vulnerability scan |
| `scan_timeout_seconds` | No | `300` | Scan wait timeout |
| `max_critical_vulns` | No | `0` | Fail threshold for critical vulns |
| `max_high_vulns` | No | `5` | Fail threshold for high vulns |

## Secrets

| Secret | Required | Description |
|---|---|---|
| `harbor_username` | Yes | Harbor robot account username |
| `harbor_password` | Yes | Harbor robot account password |

## Outputs

| Output | Description |
|---|---|
| `image_digest` | Image digest from the build |
| `image_tag` | Tag applied to the image |
| `full_image_ref` | Full `registry/project/image:tag` reference |
| `cache_ref` | This week's build cache reference (empty when the cache is off); another build of the same Dockerfile, e.g. a GHCR publish, can read it with `cache-from: type=registry,ref=<cache_ref>` |
| `scan_status` | Vulnerability scan status |
| `scan_critical` | Number of critical vulnerabilities |
| `scan_high` | Number of high vulnerabilities |

## Examples

### Minimal (defaults)
```yaml
jobs:
  build:
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-harbor.yml@v1
    with:
      harbor_registry: ${{ vars.HARBOR_REGISTRY }}
      harbor_project: ${{ vars.HARBOR_PROJECT }}
      harbor_image: ${{ vars.HARBOR_IMAGE }}
    secrets:
      harbor_username: ${{ secrets.HARBOR_USERNAME }}
      harbor_password: ${{ secrets.HARBOR_PASSWORD }}
```

### Skip scan, custom runner
```yaml
jobs:
  build:
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-harbor.yml@v1
    with:
      harbor_registry: ${{ vars.HARBOR_REGISTRY }}
      harbor_project: ${{ vars.HARBOR_PROJECT }}
      harbor_image: ${{ vars.HARBOR_IMAGE }}
      scan_enabled: false
      runs_on: ubuntu-latest
    secrets:
      harbor_username: ${{ secrets.HARBOR_USERNAME }}
      harbor_password: ${{ secrets.HARBOR_PASSWORD }}
```

### Strict security policy
```yaml
jobs:
  build:
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-harbor.yml@v1
    with:
      harbor_registry: ${{ vars.HARBOR_REGISTRY }}
      harbor_project: ${{ vars.HARBOR_PROJECT }}
      harbor_image: ${{ vars.HARBOR_IMAGE }}
      max_critical_vulns: 0
      max_high_vulns: 0
    secrets:
      harbor_username: ${{ secrets.HARBOR_USERNAME }}
      harbor_password: ${{ secrets.HARBOR_PASSWORD }}
```

### Using outputs in a downstream job
```yaml
jobs:
  build:
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-harbor.yml@v1
    with:
      harbor_registry: ${{ vars.HARBOR_REGISTRY }}
      harbor_project: ${{ vars.HARBOR_PROJECT }}
      harbor_image: ${{ vars.HARBOR_IMAGE }}
    secrets:
      harbor_username: ${{ secrets.HARBOR_USERNAME }}
      harbor_password: ${{ secrets.HARBOR_PASSWORD }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.full_image_ref }}"
```

## Composite Action vs Reusable Workflow

This project uses a **reusable workflow** (`workflow_call`) rather than a composite action because:

- The pipeline has **multiple jobs** (build → scan) with outputs flowing between them
- Composite actions are limited to **steps within a single job**
- Reusable workflows natively support **secrets** (composite actions require passing them as inputs)
- Reusable workflows preserve **job-level parallelism** and **conditional execution**

Use composite actions when you need a reusable *building block* within a job (e.g., "setup Harbor CLI"). Use reusable workflows when you need a reusable *entire pipeline*.

# Reusable Workflow: Docker Build & Push (GHCR)

The GHCR counterpart to the Harbor workflow, for a repository whose image the cluster pulls
straight from `ghcr.io`. It exists so a **public** repository's build never runs on the
organisation's self-hosted runners: those runners' token can read cluster secrets, and
"Allow public repositories" is off on the runner group. GitHub-hosted standard runners are
**free for public repositories**, so a public repo builds here at no cost — and with no cluster
identity at all.

There are no registry secrets: the image is pushed to `ghcr.io` with the run's own
`GITHUB_TOKEN`. After the push, [Trivy](https://github.com/aquasecurity/trivy) scans the image
**by digest** and the job fails on a HIGH or CRITICAL vulnerability or secret. The Dockerfile is
scanned for misconfiguration too, but **advisably** — it is reported in the log and never fails the
job, because a Dockerfile that deliberately runs as root is a repository's decision, not this
workflow's. A public repo that reaches GHCR this way replaces both Harbor and the self-hosted
runner.

## Setup

This reusable workflow lives in the same shared repository as the others:

```
vchatela-org/shared-workflows
└── .github/
    └── workflows/
        └── docker-build-push-ghcr.yml   ← this file
```

## Usage (in any consuming repo)

Create `.github/workflows/docker-build-push.yml`:

```yaml
name: Build and Push Docker Image to GHCR

on:
  push:
    branches: [ 'main' ]
    tags: [ 'v*' ]
  workflow_dispatch:   # lets release-please.yml start it on a release tag

# Least privilege by default; the job below grants what it needs.
permissions:
  contents: read

jobs:
  docker-build-push:
    if: github.repository == 'vchatela-org/my-app'   # a fork has neither the token nor the package
    permissions:
      contents: read
      packages: write
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-ghcr.yml@v1
    with:
      image_name: my-app
```

The `packages: write` grant is not optional: a reusable workflow can only ever hold a **subset**
of the caller's permissions, so without it the push is denied with a permissions error.

## Versioning

Versioned exactly as the Harbor workflow — pin to a tag rather than `@main` (see
[Versioning](#versioning) above): `@v1` follows the latest `v1.x.y`, `@v1.0.0` is immutable,
`@main` is for testing only.

## Image labels

Identical to the Harbor workflow (see [Image labels](#image-labels) above): every image carries
docker/metadata-action's OCI labels, and the empty ones are dropped so they never blank the
Dockerfile's or the base image's. The `org.opencontainers.image.source` label is what lets
Renovate link a `ghcr.io` image to its repository's release notes.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `image_name` | Yes | — | Image name under `ghcr.io/<owner>/` (e.g. `my-app`) |
| `dockerfile` | No | `Dockerfile` | Path to the Dockerfile |
| `context` | No | `.` | Docker build context |
| `build_args` | No | `""` | Newline-separated build args |
| `platforms` | No | `linux/amd64` | Target platforms |
| `runs_on` | No | `ubuntu-latest` | Runner label; hosted by default, so a public repo never reaches the self-hosted set. A private repository may pass `arc-runner-set`. |
| `scan_enabled` | No | `true` | Run the Trivy scans |

## Outputs

| Output | Description |
|---|---|
| `image_digest` | Digest of the pushed image (`sha256:…`) — pin the deployment to this |
| `image_ref` | Image reference without a tag (`ghcr.io/<owner>/<image>`) |
| `version` | Primary version tag chosen by docker/metadata-action |

The deployment should pin `ghcr.io/<owner>/<image>:<tag>@sha256:<digest>`: the tag reads, the
digest cannot be moved under it. Read the value from the job summary, or from a downstream job
as `${{ needs.build.outputs.image_digest }}`.

## Examples

### A monorepo image at a sub-path

```yaml
jobs:
  docker-build-push:
    permissions: { contents: read, packages: write }
    uses: vchatela-org/shared-workflows/.github/workflows/docker-build-push-ghcr.yml@v1
    with:
      image_name: my-app
      context: .
      dockerfile: apps/api/Dockerfile
```

### Multi-architecture

```yaml
    with:
      image_name: my-app
      platforms: linux/amd64,linux/arm64
```

# Reusable Workflow: Release PR (release-please)

[release-please](https://github.com/googleapis/release-please) reads the
[conventional commits](https://www.conventionalcommits.org/) on the default branch and keeps
**one release PR** open with the next version and its `CHANGELOG.md` entry. Features and fixes
pile up in it until you merge it; merging it is the release:

1. release-please tags `vX.Y.Z` and publishes the GitHub Release with the same notes;
2. this workflow starts the caller's build workflows on that tag (`workflow_dispatch`, the one
   event the default `GITHUB_TOKEN` may trigger: a tag it creates starts nothing by itself), so
   no personal token is needed and the builds see the tag as their ref, as on a pushed tag.

## Setup (once per repository)

- **Settings → Actions → General → "Allow GitHub Actions to create and approve pull requests"**
  must be on, in the organization and in the repository, or release-please cannot open its PR.
- Each build workflow listed in `build_workflows` must have `workflow_dispatch:` among its triggers.
- The caller grants the four permissions below even with no build workflow: GitHub checks a
  nested job's permissions when the run starts.
- **Merge PRs by squash**, with the PR title as the commit subject and an empty body (merge
  commits stay allowed for the odd case, but a release-please repository doesn't use them):

  ```bash
  gh api -X PATCH repos/<owner>/<repo> \
    -F allow_squash_merge=true -F allow_rebase_merge=false \
    -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=BLANK \
    -f merge_commit_title=PR_TITLE -f merge_commit_message=BLANK
  ```

  Rebase-merging is turned off: it would land every branch commit, as a merge commit does.
  A merge commit's body is emptied too, or text copied into it could be parsed as more
  entries. GitHub refuses `MERGE_MESSAGE` with an empty body (its valid pairs are
  `PR_TITLE`/`PR_BODY`, `PR_TITLE`/`BLANK`, `MERGE_MESSAGE`/`PR_TITLE`), so a merge commit
  takes the PR title: one more entry on top of the branch's own commits, another reason to
  squash. These are the merge dialog's prefill: keep it as is.

  The PR title, plus GitHub's `(#N)`, is then the PR's one line in the release notes and
  decides the bump; [`pr-title.yml`](#pr-title-check-pr-titleyml) checks it. Why the body stays
  empty: release-please parses the whole commit message, and in a body copied from the PR a
  paragraph starting with `fix:` becomes an entry of its own (marked breaking when a
  `BREAKING CHANGE:` line follows), and a `Release-As:` line forces the version.
- Add three files, and the title check.

`.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    branches: [ 'main' ]
  workflow_dispatch:

permissions:
  contents: write
  issues: write
  pull-requests: write
  actions: write

jobs:
  release:
    uses: vchatela-org/shared-workflows/.github/workflows/release-please.yml@v1
    with:
      build_workflows: docker-build-push.yml ghcr-publish.yml
```

`.github/workflows/pr-title.yml`:

```yaml
name: PR title

on:
  pull_request:
    branches: [ main ]
    types: [ opened, edited, synchronize, reopened ]

permissions: {}

jobs:
  title:
    uses: vchatela-org/shared-workflows/.github/workflows/pr-title.yml@v1
```

`.release-please-manifest.json`, the current version (the latest tag, without its `v`):

```json
{ ".": "0.9.0" }
```

`release-please-config.json`:

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "simple",
  "include-component-in-tag": false,
  "bump-minor-pre-major": true,
  "bump-patch-for-minor-pre-major": false,
  "changelog-sections": [
    { "type": "feat", "section": "Features" },
    { "type": "fix", "section": "Bug Fixes" },
    { "type": "perf", "section": "Performance" },
    { "type": "revert", "section": "Reverts" },
    { "type": "deps", "section": "Dependencies" },
    { "type": "docs", "section": "Documentation", "hidden": true },
    { "type": "refactor", "section": "Refactoring", "hidden": true },
    { "type": "test", "section": "Tests", "hidden": true },
    { "type": "build", "section": "Build", "hidden": true },
    { "type": "ci", "section": "CI", "hidden": true },
    { "type": "chore", "section": "Chores", "hidden": true },
    { "type": "style", "section": "Style", "hidden": true }
  ],
  "packages": {
    ".": {
      "version-file": "VERSION",
      "extra-files": [
        { "type": "generic", "path": "app/__version__.py" }
      ]
    }
  }
}
```

- `version-file` is the file holding only the version (`simple` type); `extra-files` lists any
  other file carrying it. Mark the line in that file with a block, so the line itself stays
  as it was (a check that parses `__version__ = "X"` keeps working):

  ```python
  # x-release-please-start-version
  __version__ = "0.9.0"
  # x-release-please-end
  ```

  Drop either key if the repository has no such file. `release-type` can also be `python` or
  `node` for a package manifest.
- **The first release PR starts at the manifest's version**: release-please looks for that
  version's GitHub Release, then for its tag (`v0.9.0`), and only collects the commits after it.
  No GitHub Release needs to exist beforehand.
- **Versions while 0.x**: a `feat` bumps the minor, any other listed type the patch, and a
  breaking change (`feat!:` or a `BREAKING CHANGE:` footer) the minor (`bump-minor-pre-major`).
  To force a version, set `"release-as": "X.Y.Z"` in the package's entry of
  `release-please-config.json`: the next release PR, which opens once a listed change is
  pending, proposes it. Remove it once `vX.Y.Z` is out: from then on the workflow refuses to run
  until it is gone (release-please would propose it again). A `Release-As:` footer in a commit
  works too, but a malformed one stays in history and breaks every run until the next release.
  Hidden types never make a release on their own. A revert counts only as `revert: <subject>`: `git revert`'s own `Revert "..."` is not a
  conventional commit, so reword it.
- **Dependencies**: Dependabot's commit prefix decides what reaches the notes. `prefix-development`
  only exists for some ecosystems (npm, pip, bundler, composer, maven, mix), so set it per block:

  ```yaml
    - package-ecosystem: "pip"          # also npm
      commit-message:
        prefix: "deps"                  # runtime: listed, makes a patch release
        prefix-development: "chore"     # dev: hidden
    - package-ecosystem: "docker"
      commit-message:
        prefix: "deps"                  # every FROM, build stages included
    - package-ecosystem: "github-actions"
      commit-message:
        prefix: "ci"                    # hidden
  ```

Once this is in, don't bump the version or tag by hand: merge the release PR. The workflow
refuses to run release-please while a `v*` tag is above the manifest (a release cut by hand, or a
stray tag) or a `release-as` is already tagged (left after its release); the error says what to put
right. It does not catch a hand-pushed tag equal to the version of the open release PR: merging that
PR then publishes on the hand-made tag. Don't push tags. If a build fails
to start, re-run the failed `dispatch-builds` job; it skips a workflow already started on that tag.

## Limits

- **Why squash, not merge commits**: with a merge commit, release-please reads every commit the
  branch brings (each `fix: review findings` becomes a line of the notes), and since it walks
  history by commit date and stops at the last release, a branch commit dated before that
  release but merged after it is never seen. A squash commit is one entry, dated at the merge.
  If a merge commit is used anyway, first update the branch with a rebase
  (`gh pr update-branch --rebase <PR>`), which re-dates its commits.
- **The release PR runs no CI**: it is pushed with `GITHUB_TOKEN`, whose events start no
  workflow. It only touches the version files and `CHANGELOG.md`; the push checks run on the
  default branch once it is merged. A required status check would block it for good: that
  would need a GitHub App token for release-please instead.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `build_workflows` | No | `""` | Caller workflow files to start on the new tag, space-separated |
| `config_file` | No | `release-please-config.json` | release-please config |
| `manifest_file` | No | `.release-please-manifest.json` | release-please manifest |
| `runs_on` | No | `ubuntu-latest` | Runner label; `gh` is installed when missing, as on the ARC runner image. A private repository may pass `arc-runner-set` |

## Outputs

| Output | Description |
|---|---|
| `release_created` | `true` when the run created a release, empty otherwise |
| `tag_name` | The new tag (e.g. `v1.4.0`) |
| `version` | The new version (e.g. `1.4.0`) |

# PR title check (`pr-title.yml`)

Fails the PR unless its title reads `type(scope)!: subject` (scope and `!` optional) with a
type from the `types` input, by default the release-please config's sections: `feat fix perf
revert deps docs refactor test build ci chore style`. A bash test, no third-party action;
`edited` in the caller's triggers runs it again when the title is fixed (a re-run of the old
run would check the old title). Dependabot titles pass (`deps: Bump …`, `chore(deps): Bump …`).

It is advisory: a red title check means "don't merge yet", and nothing enforces it. It cannot
be a required status check, because the release PR runs no workflow and would never get it.

| Input | Required | Default | Description |
|---|---|---|---|
| `types` | No | the twelve above | Allowed types, whitespace-separated |
| `runs_on` | No | `ubuntu-latest` | Runner label; hosted, so a fork's PR never reaches the self-hosted runners. A private repository may pass `arc-runner-set` |
