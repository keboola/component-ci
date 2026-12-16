# component-ci

Shared GitHub Actions and reusable workflows for Keboola component CI/CD pipelines.

This repo holds two separate things. Never change one for the other:

| Part | Files | Used by |
|------|-------|---------|
| Per-repo pipeline | `.github/workflows/component-pipeline.yml`, `actions/` | One repository per component (sections below from Quick Start on) |
| Monorepo workflows | `.github/workflows/monorepo-*.yml`, `actions/monorepo/` | `keboola/components` and monorepos that hold its kit in a subfolder |

## Monorepo workflows

The root CI of `keboola/components` (the kit) lives here once, so a CI change is one PR here instead of one copy per
monorepo. The tools these workflows run (`tools/release`, `tools/component`) stay in the kit; the workflows say only
which tool runs when. What the steps do: the kit's `docs/release.md`.

| Workflow | Caller (in the monorepo) | Does |
|----------|--------------------------|------|
| `monorepo-ci.yml` | `ci` on `pull_request` and `merge_group` | verify the changed folders, release rules; in the merge queue also the `After release` section of the PR description |
| `monorepo-after-release.yml` | `after-release` on `pull_request`, also when the description is edited | the `After release` section of the PR description (kit: `docs/release.md`) |
| `monorepo-test-image.yml` | `test-image` on push to branches other than `main` | build and push test images, run test configs |
| `monorepo-publish.yml` | `publish` on push to `main` and `workflow_dispatch` | release raised versions; a dispatch is a dry run |
| `monorepo-drift.yml` | `drift` on `schedule` (weekly) and `workflow_dispatch` | live Developer Portal tags against the versions on `main`; a red run asks Component Factory Bot for a CFTL ticket |
| `monorepo-devin-rerun.yml` | `devin-rerun` on `status` | when Devin Review reports `success` on the last commit of a pull request and the `devin` job of its `ci` run has failed: runs the failed jobs of that run again |

Separate workflows, because a monorepo runs them on different events with different rules: the PR checks give the
required check `ci-ok`, test images build on every branch push and are cancelled by the next push, a release on
`main` must never be cancelled, and the description check runs again on every edit of the description, which must
not start the whole CI again. One caller file per workflow keeps those triggers and concurrency apart. (The per-repo
pipeline needs one workflow: one push event drives test, build and deploy there.)

`monorepo-drift.yml` is apart from the others: it runs on a schedule, only reads the Developer Portal
(`tools/release drift`) and is not a required check, so it never blocks a PR or a release. The report is in the run
summary. A run of `main` checks out `main` as it is after the wait for running publish runs, not the commit the run
started with. Only a red run (a tag differs, an app cannot be read, the check could not run) uploads the report as the
artifact `drift-report-<run attempt>` and calls Component Factory Bot (`keboola/ticket-factory-agent`,
`POST /github/drift`) with a GitHub Actions OIDC token and an empty body; the bot verifies the token, downloads the
artifact of that run attempt itself and files or rewrites the CFTL ticket `Developer Portal drift: <repo>`. No secret
is shared with the bot. A run from another branch than the caller's `main`, or with this file from another branch than
`master`, is a test for the bot: it answers what it would do and writes nothing.

With the input `devin-review: true`, `monorepo-ci.yml` has one more job, `devin`: it fails until Devin Review has
reviewed the last commit of the pull request, so `ci-ok` stays the one required check. Devin Review (account
`devin-ai-integration[bot]`) never approves: it posts findings as review threads and reports on the commit status
`Devin Review` (`pending`, then `success`, also with findings).
- **The rules** are the kit's `scripts/devin-status.sh`, the script `ready-pr.sh` follows too. Only its answer
  "DONE: Devin Review finished" passes. `WAIT`, `ACT` and `HUMAN` fail the job, and so does the `DONE` that says
  Devin Review does not run in the repository; the line says why. Only statuses written by Devin's own account
  count.
- **Nothing waits for Devin.** The job reads the state once, as the last job of `ci`. On a small pull request Devin
  is often not done by then (its `success` must also be 2 minutes old). When it is not, `ci-ok` is red until Devin
  reports `success`: that status starts the caller's `status` workflow (`monorepo-devin-rerun.yml`), which waits
  2 minutes and, when the `devin` job of the commit's `ci` run has failed, runs the failed jobs of that run again.
  A run that is still in progress cannot be run again: a `devin` job that has not started reads the new state
  itself; for one that has started, the workflow waits up to 5 minutes for the run to end, then fails and asks for
  a rerun by hand.
- **No emergency exit.** At Devin's spend limit, or when Devin skips a review, the job stays red on every pull
  request until a human puts Devin right, or the caller sets `devin-review: false`.
- **Merge queue:** the job does not run. A pull request enters the queue only with `ci-ok` green, and a new commit
  removes it from the queue.
- **Open findings** are not this check's job: require conversation resolution in a ruleset of the repository.
- **Limits.** The job checks out the base branch, so a pull request cannot change the script or the settings that
  judge it. A `pull_request` run still takes the caller file from the pull request itself: one that edits its caller
  file (`devin-review: false`) can pass, as with every other rule of `ci`. When the `devin` job has failed, the
  rerun starts every failed job of the run again, also failed component tests. When one commit is the head of two
  open pull requests, only the newest `ci` run is started again. A pull request from a fork is not run again by the
  workflow: when Devin finishes it late, someone runs its failed jobs again by hand. A pull request with a merge
  conflict gets no `ci` run at all (GitHub starts none).

The steps the jobs share are composite actions in `actions/monorepo/`; the workflows hold only the plans, the
matrices and the order of steps:

| Action | Does | Used by |
|--------|------|---------|
| `checkout` | the monorepo (the event's commit, or `ref` when given), then the kit's `main` into `kit_path` with the deploy key (when not `.`) | every job |
| `build` | Docker Hub login, `tools/release build` as `<app>:latest` | test-image, publish |
| `release-tag` | the version must be higher than the live tag (`tools/release publish-check`); a dry run only warns | publish, follow |
| `ecr-tag` | ECR login, the tag must be `absent` (publish) or `present` (follow); a dry run only warns | publish, follow |
| `set-tag` | set the tag in the Developer Portal, check it is live | publish, follow |
| `sync-properties` | write `component_config/` to the Developer Portal | publish, follow |

Inputs:

| Input | Workflows | Default | Description |
|-------|-----------|---------|-------------|
| `kit-path` | all but devin-rerun | `.` | Where the kit is: `.` in the kit itself; a subfolder (e.g. `public`) gets `keboola/components` `main` checked out with the read-only deploy key in the caller's secret `PUBLIC_KIT_DEPLOY_KEY` |
| `folder` | publish | `""` | Folder to dry-run on `workflow_dispatch` |
| `test-red` | drift | `false` | Branch tests only: end the check red although nothing differs, to test the report upload and the bot call. Ignored on `main` |
| `devin-review` | ci | `false` | `true` where Devin Review reviews pull requests: adds the `devin` job |
| `ci-workflow` | devin-rerun | `ci.yml` | File name of the caller of `monorepo-ci.yml` in the caller repo |

A caller must:
- pass `secrets: inherit`: the jobs read the caller's repository secrets and variables, and the `ci-<folder>` and
  `release-<vendor>` environments of the caller repo;
- grant `contents: read`, `actions: read` and `pull-requests: read` to `ci` (publish: `contents: read`;
  after-release: `contents: read` and `pull-requests: read`; drift: `contents: read`, `actions: read` and
  `id-token: write`, which lets the job ask GitHub for the OIDC token); a called workflow cannot raise them, and a
  caller that grants less than a job here asks for does not start at all. This also hits "Re-run all jobs" on a run
  made before the caller got a permission (the run keeps its old caller file and takes the workflow here anew):
  update the PR's branch instead, a new run has the caller file of the current base branch;
- keep its own `concurrency` group; the workflows here set none, because a shared group cancels the caller;
- keep the `ci-ok` job itself (`needs: ci`, fails unless `needs.ci.result` is `success`), so the required check of
  its merge-queue ruleset keeps the name `ci-ok`. A job of a called workflow reports as `<caller job> / <job>`;
- grant `statuses: read` in the caller of `monorepo-ci.yml`, whether it sets `devin-review` or not: the `devin` job
  asks for it, and GitHub checks the permissions of every job before it looks at the job's `if`;
- for `devin-review: true`: add a workflow on `status` only that calls `monorepo-devin-rerun.yml`, with
  `permissions: {}` on the workflow and `actions: write`, `pull-requests: read`, `contents: read` on the calling job;
- keep the `PUBLISH_ENABLED` switch on its `publish` job: the repo decides whether a push to `main` releases;
- for drift: name the caller file `.github/workflows/drift.yml` (the bot checks the name), trigger it only on
  `schedule` and `workflow_dispatch`, and set the secret `TICKET_FACTORY_URL` (the bot's `https://` address, no
  path). It is a secret only to keep the address out of the logs of a public repository, which print variables in
  clear. Without the secret the run is still red, but no ticket is filed. It uses the same
  `KBC_DEVELOPERPORTAL_USERNAME_<VENDOR>` / `KBC_DEVELOPERPORTAL_PASSWORD_<VENDOR>` as test-image.

```yaml
jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/monorepo-ci.yml@master
    with:
      kit-path: public   # omit in keboola/components
    secrets: inherit
```

The repository variable `AFTER_RELEASE_LEVEL` of the caller decides what a missing `After release` section does, in
both workflows: `error` fails the check, anything else (also when the variable does not exist) only shows a warning.

Callers use `@master` (decided 2026-11-12; no tag or SHA pin), as the kit follows its own `main`: a merge here reaches every monorepo at once, with no bump
PRs. So treat a PR here like a change to the release workflows themselves:
- **Test before merge:** the workflows call the actions at `@master`. On your branch, point them at the branch
  (`actions/monorepo/<action>@<branch>`), and point a caller branch in a monorepo at it too. Change one folder's code
  there (never its `version`), open it as a draft PR, and show `ci-ok` green and the test image built. Then close that
  PR and set every ref back to `@master` in this PR: `grep -rn '@<branch>' .github actions` must find nothing.
  A publish dry run cannot run from a branch (the release environments allow only `main`); start one from `main`
  (Actions > publish > Run workflow) right after the merge.
  Drift: change no component and no `version`, in no test. On the caller branch give `drift.yml` a temporary `push`
  trigger: that run must be green and must not call the bot. Then pass `test-red: true` (ignored on `main`): the run
  ends red although nothing differs, uploads the report and calls the bot, which must answer `"mode":"test"` with
  `would_create` or `would_update` and `"report":"read"` (the step log prints the answer); no ticket may appear in
  Linear. Close that PR unmerged. This test always writes a report, so it does not cover a run that fails before the
  report exists (the checkout failed, the check timed out). Such a run still calls the bot, on purpose. For a run of
  `main` the bot then files the ticket and says in it that the run wrote no report; for a branch test it writes
  nothing, as always. Only the bot's own tests cover that path.
- **Kit first, then here:** the kit's tools move with the kit's `main`, the workflows with `master` here. A workflow
  change that needs a new or changed tool: merge the kit PR first (the tool must keep working with the workflows
  still on `master`), then the PR here. Removing a tool: first the PR here that stops calling it, then the kit PR.
- **An action change works with the previous workflow too:** a run loads the workflow once, at its start, but each
  `actions/monorepo/<action>@master` when its job starts. A merge during a run (a publish waits in its concurrency
  group, so this can take minutes) makes the old workflow call the new action. So a new input always has a default; a
  renamed input keeps the old name working until a later PR removes it; new behaviour is a new input or a new
  action, never a silent change of an existing one.
- **Trust:** whoever can merge here changes what runs with the monorepos' release credentials. Release credentials
  still come only from environments that allow `main` of the caller repo.
- **Never `pull_request_target`** in the monorepo workflows or their callers: it gives fork PRs the base repository's
  secrets.
- **A broken file here stops both monorepos:** a workflow that fails to start gives no `ci-ok`, so PRs and the merge
  queues of both repos wait. Fix forward or revert here; nothing in the monorepos catches it first.

## Quick Start (Standard Components)

Replace your entire `push.yml` with:

```yaml
name: CI
on:
  push:
    branches-ignore: [main]
    tags: ["*"]
concurrency: ci-${{ github.ref }}

jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/component-pipeline.yml@master
    with:
      app_id: "kds-team.ex-my-component"
      vendor: "kds-team"
    secrets: inherit
```

### With optional parameters

```yaml
jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/component-pipeline.yml@master
    with:
      app_id: "kds-team.ex-my-component"
      vendor: "kds-team"
      kbc_test_configs: "12345 67890"
      test_command: "python -m pytest tests/ --tb=short -q"
      dockerfile: "./Dockerfile"
      docker_build_target: "production"
    secrets: inherit
```

### Running tests via Docker Compose

Opt into compose-based testing when the test container needs auxiliary services
(e.g. an SFTP server, a database). The pipeline runs
`docker compose up <service> --exit-code-from <service> --build` against the
compose file in your repo. The production image pushed to ECR is still built
separately from your `Dockerfile`.

```yaml
jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/component-pipeline.yml@master
    with:
      app_id: "kds-team.ex-my-component"
      vendor: "kds-team"
      use_docker_compose: true
      # Optional — defaults shown:
      # compose_file: "docker-compose.yml"
      # compose_service: "test"
    secrets: inherit
```

In compose mode the `test_command` and `test_build_target` inputs are ignored —
the test command and build live in the compose service definition.

## Reusable Workflow Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `app_id` | Yes | - | Component ID (e.g. `kds-team.ex-airtable`) |
| `vendor` | Yes | - | Developer Portal vendor (e.g. `kds-team`) |
| `kbc_test_configs` | No | `""` | Space-separated KBC test config IDs |
| `test_command` | No | `python -m pytest tests/ --tb=short -q` | Test command to run in container |
| `dockerfile` | No | `./Dockerfile` | Path to Dockerfile |
| `docker_build_target` | No | `""` | Docker build target for multi-stage |
| `context` | No | `.` | Docker build context directory |
| `build_args` | No | `""` | Docker build args (multiline) |
| `update_properties_script` | No | `scripts/developer_portal/update_properties.sh` | Properties update script path |
| `kbc_developerportal_username` | No | `vars.KBC_DEVELOPERPORTAL_USERNAME` | Developer Portal username override |
| `tag` | No | `""` | Override the computed image tag (e.g. `0.0.1`) for one-off runs |
| `update_properties` | No | `false` | Force the `update_properties` job regardless of deploy-readiness |
| `use_docker_compose` | No | `false` | Run tests via `docker compose up` instead of `docker run` (enables test service dependencies like SFTP) |
| `compose_file` | No | `docker-compose.yml` | Path to compose file (used only when `use_docker_compose` is true) |
| `compose_service` | No | `test` | Name of the test service in the compose file (used only when `use_docker_compose` is true) |

## Secrets

All secrets should be set as **organization-level secrets** in the Keboola GitHub org. With `secrets: inherit`, each calling repo automatically passes all org secrets to the reusable workflow.

| Secret | Required | Description |
|--------|----------|-------------|
| `DOCKERHUB_USER` | Yes | Docker Hub username for ECR push |
| `DOCKERHUB_TOKEN` | Yes | Docker Hub token for ECR push |
| `KBC_DEVELOPERPORTAL_PASSWORD` | Yes | Developer Portal password |
| `KBC_STORAGE_TOKEN` | If using KBC tests | KBC Storage API token |

The `KBC_DEVELOPERPORTAL_USERNAME` should be an **org-level variable** (`vars.KBC_DEVELOPERPORTAL_USERNAME`).

### External vendors (repositories outside the Keboola GitHub org)

`secrets: inherit` only passes secrets when the caller workflow lives in the
**same GitHub organization** as the reusable workflow. Repositories in other
organizations must pass the secrets **explicitly** and provide the Developer
Portal username via the `kbc_developerportal_username` input:

```yaml
jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/component-pipeline.yml@master
    with:
      app_id: "my-vendor.ex-my-component"
      vendor: "my-vendor"
      kbc_developerportal_username: "my-vendor+github_actions"
    secrets:
      DOCKERHUB_USER: ${{ secrets.DOCKERHUB_USER }}
      DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
      KBC_DEVELOPERPORTAL_PASSWORD: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}
      KBC_STORAGE_TOKEN: ${{ secrets.KBC_STORAGE_TOKEN }}
```

Set these as repository (or your own organization's) secrets. Environment-scoped
secrets are not picked up here — `on.workflow_call` does not support the
`environment` keyword.

## Individual Actions

For repos that need custom pipelines (multi-component, multi-identity, etc.), use the actions directly:

### `keboola/component-ci/actions/push-event-info`

Determines image tag, branch info, and deploy-readiness. Follows the Hyperion standard: semantic tags are `1.2.3` (no `v` prefix), branch builds get `-run_number` suffix, deploy requires default branch + semantic tag.

```yaml
- uses: actions/checkout@v7
- uses: keboola/component-ci/actions/push-event-info@master
  id: info
# Outputs: app_image_tag, is_semantic_tag, is_default_branch, is_deploy_ready
```

### `keboola/component-ci/actions/docker-build`

Builds Docker image and uploads as artifact.

```yaml
- uses: actions/checkout@v7
- uses: keboola/component-ci/actions/docker-build@master
  with:
    app_id: "kds-team.ex-my-component"
    # Optional: dockerfile, context, build_target, build_args
```

### `keboola/component-ci/actions/docker-load`

Downloads and loads the Docker image artifact.

```yaml
- uses: keboola/component-ci/actions/docker-load@master
  with:
    app_id: "kds-team.ex-my-component"
```

### `keboola/component-ci/actions/run-tests`

Runs tests inside the Docker container. Defaults to pytest.

```yaml
- uses: keboola/component-ci/actions/run-tests@master
  with:
    app_id: "kds-team.ex-my-component"
    test_command: "python -m pytest tests/ --tb=short -q"  # default
```

### `keboola/component-ci/actions/kbc-tests`

Runs KBC platform integration tests (skipped if configs or token are empty).

```yaml
- uses: keboola/component-ci/actions/kbc-tests@master
  with:
    app_id: "kds-team.ex-my-component"
    image_tag: ${{ needs.info.outputs.app_image_tag }}
    kbc_test_configs: "12345 67890"
    kbc_storage_token: ${{ secrets.KBC_STORAGE_TOKEN }}
```

### `keboola/component-ci/actions/push-to-ecr`

Pushes Docker image to Keboola ECR.

```yaml
- uses: keboola/component-ci/actions/push-to-ecr@master
  with:
    app_id: "kds-team.ex-my-component"
    vendor: "kds-team"
    image_tag: ${{ needs.info.outputs.app_image_tag }}
    is_deploy_ready: ${{ needs.info.outputs.is_deploy_ready }}
    dockerhub_user: ${{ secrets.DOCKERHUB_USER }}
    dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
    kbc_developerportal_username: ${{ vars.KBC_DEVELOPERPORTAL_USERNAME }}
    kbc_developerportal_password: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}
```

### `keboola/component-ci/actions/deploy`

Sets release tag in Developer Portal.

```yaml
- uses: keboola/component-ci/actions/deploy@master
  with:
    app_id: "kds-team.ex-my-component"
    vendor: "kds-team"
    image_tag: ${{ needs.info.outputs.app_image_tag }}
    kbc_developerportal_username: ${{ vars.KBC_DEVELOPERPORTAL_USERNAME }}
    kbc_developerportal_password: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}
```

### `keboola/component-ci/actions/update-properties`

Updates component properties in Developer Portal.

```yaml
- uses: actions/checkout@v7
- uses: keboola/component-ci/actions/update-properties@master
  with:
    app_id: "kds-team.ex-my-component"
    vendor: "kds-team"
    kbc_developerportal_username: ${{ vars.KBC_DEVELOPERPORTAL_USERNAME }}
    kbc_developerportal_password: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}
```

## Examples

### Multi-component monorepo (like motherduck/kafka)

```yaml
name: ex-motherduck
on:
  push:
    paths: ['components/ex-motherduck/**', '.github/workflows/**']
    branches: ['*']
    tags: ['*']
concurrency: ci-ex-motherduck-${{ github.ref }}

jobs:
  ci:
    uses: keboola/component-ci/.github/workflows/component-pipeline.yml@master
    with:
      app_id: "keboola.ex-motherduck"
      vendor: "keboola"
      dockerfile: "./components/ex-motherduck/Dockerfile"
      context: "."
    secrets: inherit
```

### Multi-identity component (like meta: 1 image, 3 app IDs)

Use individual actions to build once and push/deploy to multiple component IDs:

```yaml
jobs:
  info:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.info.outputs.app_image_tag }}
      deploy: ${{ steps.info.outputs.is_deploy_ready }}
    steps:
      - uses: actions/checkout@v7
      - uses: keboola/component-ci/actions/push-event-info@master
        id: info

  build:
    needs: info
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: keboola/component-ci/actions/docker-build@master
        with:
          app_id: "keboola.ex-facebook-pages"

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: keboola/component-ci/actions/docker-load@master
        with:
          app_id: "keboola.ex-facebook-pages"
      - uses: keboola/component-ci/actions/run-tests@master
        with:
          app_id: "keboola.ex-facebook-pages"

  push:
    needs: [info, test]
    runs-on: ubuntu-latest
    strategy:
      matrix:
        app_id:
          - keboola.ex-facebook-pages
          - keboola.ex-facebook-ads-v2
          - keboola.ex-instagram-v2
    steps:
      - uses: keboola/component-ci/actions/docker-load@master
        with:
          app_id: "keboola.ex-facebook-pages"
      - uses: keboola/component-ci/actions/push-to-ecr@master
        with:
          app_id: ${{ matrix.app_id }}
          vendor: "keboola"
          image_tag: ${{ needs.info.outputs.tag }}
          is_deploy_ready: ${{ needs.info.outputs.deploy }}
          dockerhub_user: ${{ secrets.DOCKERHUB_USER }}
          dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
          kbc_developerportal_username: ${{ vars.KBC_DEVELOPERPORTAL_USERNAME }}
          kbc_developerportal_password: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}

  deploy:
    needs: [info, push]
    if: needs.info.outputs.deploy == 'true'
    runs-on: ubuntu-latest
    strategy:
      matrix:
        app_id:
          - keboola.ex-facebook-pages
          - keboola.ex-facebook-ads-v2
          - keboola.ex-instagram-v2
    steps:
      - uses: keboola/component-ci/actions/deploy@master
        with:
          app_id: ${{ matrix.app_id }}
          vendor: "keboola"
          image_tag: ${{ needs.info.outputs.tag }}
          kbc_developerportal_username: ${{ vars.KBC_DEVELOPERPORTAL_USERNAME }}
          kbc_developerportal_password: ${{ secrets.KBC_DEVELOPERPORTAL_PASSWORD }}
```
