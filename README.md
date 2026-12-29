# SpokeOps GitHub Action

Run a SpokeOps deploy, redeploy, release or rollback, migration, stack plan or apply, Terraform plan or apply, approval of your own Terraform plan, preview environment, removal request, wait, outputs read, value save or job from a workflow. The Action signs in with your workflow's OIDC token, so no secret is stored. A pipeline that signs in with a client secret is refused.

This is version 1.20.0, for the `/v1` contract 1.20.0.

The Action is a thin wrapper around the SpokeOps CLI binary. Each version of the Action pins one CLI release and the sha256 of each of its binaries. The step downloads the binary for the runner's platform, checks its sha256, and only then runs it. A platform the release did not build fails the step before any download.

## Use it

```yaml
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: spokeops/spokeops-action@<commit>
        with:
          command: deploy
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          blueprint: bp-container-app
          instance: orders-api
          environment: dev
          spoke: ${{ vars.SPOKEOPS_SPOKE }}
          inputs: |
            target_port=80
        env:
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_IDENTITY }}
```

Replace `<commit>` with the full commit SHA of a release. The release page shows it, and the pipeline's Set up tab writes it for you. A commit can't be moved, so the job runs the release you chose. To update, use a newer release's commit. `spokeops/spokeops-action@v1` follows each release, so a job that runs `@v1` takes each new 1.x release, security fixes included. When the CLI a job runs is older than a release with security fixes, its log says so in a warning.

`SPOKEOPS_IDENTITY` is the Registration ID on the pipeline's Set up tab, after you add it with Add a pipeline on the Pipelines page. The client id and tenant id belong to the Entra application you registered. You can pass them as `client-id`, `tenant-id` and `identity` inputs instead of environment variables.

`spoke` is the inventory id of the spoke the deploy lands in, and `environment` is the environment it counts as. They are the `/v1` deploy body's `targetSpokeInventoryId` and `environment`. Keep the spoke id in a repository variable, here `SPOKEOPS_SPOKE`.

You can also copy a released version of the Action into `.github/actions/spokeops/` and use `uses: ./.github/actions/spokeops`. It downloads and checks the CLI binary the same way. To download from your own copy of the release, set `SPOKEOPS_DOWNLOAD_BASE` to an https folder that holds its files. The sha256 check still applies. With your own copy, pin the Action's commit, and copy a new release before you move to it. Behind a SpokeOps hub firewall, turn on **Azure DevOps agents** or **GitHub Actions runners** (hub 1.21.0 or newer), or set `SPOKEOPS_DOWNLOAD_BASE` to a host the hub allows.

## Inputs

| Input | Meaning |
|---|---|
| `command` | `deploy`, `redeploy`, `stack-deploy`, `run-wait`, `proposal-wait`, `cascade-wait`, `outputs`, `cancel-run`, `release`, `release-promote`, `release-rollback`, `release-retry`, `migrate`, `migration-wait`, `plan`, `apply`, `terraform-plan`, `terraform-apply`, `terraform-check`, `stack-export`, `stack-get`, `preview-up`, `preview-close`, `environment-promote`, `destroy-request`, `request-ack`, `value-set`, `value-delete`, `job-run` or `job-wait` |
| `workspace` | Workspace id (or set `SPOKEOPS_WORKSPACE`) |
| `blueprint`, `environment`, `spoke` | For `deploy`. `spoke` also for `stack-deploy`; `blueprint` and `environment` do nothing there. For `environment-promote`, `environment` is where the instance is promoted to and `spoke` the target spoke. For `value-set` and `value-delete`, `environment` is the environment the value is for |
| `instance` | `deploy`: the instance name. `redeploy`, `outputs`, `release`, `release-promote`, `release-rollback`, `release-retry`, `environment-promote`, `migrate`, `destroy-request`: the instance id. `stack-export`: an instance id, to write its instance file instead of a stack file. `job-run`: the app or database the job runs on |
| `inputs`, `inputs-file` | Blueprint inputs, one `key=value` per line, or a JSON file |
| `advanced-variables` | For `deploy` and `redeploy`: module variables the blueprint form does not show, one `NAME=JSON` per line. On `redeploy`, `NAME=null` removes one |
| `input-files` | For `deploy` and `redeploy`: files to upload, one `KEY=@path` per line. Each file is stored in SpokeOps, up to 4 MB, and `KEY` is set to its reference. `KEY` is an input, or `LIST.ROW.CELL` for one cell of a list's row, the row by its number from 0 or its name |
| `id` | The run, proposal, cascade, migration or job id for the wait and cancel commands, and the run id for `request-ack` (it asks a person to acknowledge the replace that run stopped on) |
| `stack-set`, `base-name` | For `stack-deploy`: the id of the curated Solution to deploy, and the stack's base name. `base-name` also names the stack for `stack-export`, `stack-get` and `destroy-request` (with `spoke`, the spoke's name or id) |
| `image`, `traffic`, `label` | For `release`: the image by digest, `all` or `hold`, and a name for a held release. For `migrate`, `image` is your own migration image, and for `job-run` the image the job runs |
| `swap` | For `release`: swap the staging slot into production instead of naming an image. Not with `image` |
| `package-url`, `package-sha256` | For `release` to a Function App: the https address of the package (no password, signature or query) and its SHA-256, instead of `image` or `swap`. Give exactly one of the three |
| `migrate-commit`, `migrate-image` | For `release` (an image, a swap or a package): run a migration first, from the SQL at this commit or from your own migration image. The release goes live only if it finished. `migration-command`, `migration-args`, `migration-env` and `timeout-seconds` describe the migration image |
| `release-id` | For `release-promote` and `release-retry`: the run id the release returned. For `release-rollback`: the release to roll back; empty means the instance's newest |
| `rollback-to`, `health-timeout`, `allow-unverified` | For `release-rollback`: go back to the image of this earlier release instead of the one served before. For `release` and `release-rollback`: how many seconds the new revision may take to answer as healthy (30 to 1800). For the release commands: exit 0, not 17, when the release went through but SpokeOps could not check its health |
| `commit` | For `migrate`: the commit whose SQL SpokeOps runs. Give one of `commit`, `image`, `sql-image` or `source-ref`. For `terraform-plan` and `terraform-apply`: the commit to run, when it isn't the one the job builds |
| `migration-command`, `migration-args`, `migration-env` | For `migrate` with `image` (and `release` with `migrate-image`): the command and the arguments, one per line, and non-secret `KEY=value` lines |
| `sql-image` | For `migrate`, when the app's SQL lives in an image: the image with your SQL files, by digest |
| `source-ref`, `source-repo` | For `migrate`, when the app's SQL lives in a Git repository: the branch, tag or commit to run (a branch or tag runs at the commit it points at now), and optionally another https repository on the same host as the app's |
| `migration-secret-env` | For `migrate` with `image`: environment variables your image gets from Variables & Secrets, one `NAME=ENTRY` line each, where `ENTRY` is the entry's name. No value passes through the workflow |
| `file`, `base-name-override`, `plan-id` | For `plan` and `apply`: the stack file to read, a base name that replaces the file's own, and (for `apply`) the plan a person read, or `auto` for the newest plan of this file's exact bytes. `file` takes one path or pattern per line, such as `infra/*.stack.yaml`: each file is planned or applied in turn, the log has one JSON line for each, and the exit is the worst (42 over 41 over 40 over 0). Two files that name the same stack on the same spoke are refused, and so is a pattern that matches no file (exit 2) |
| `changed-only` | For `plan` and `apply`: only the files this change touched, read with git against the pull request's base branch, or against the commit before on a push. Check out with `fetch-depth: 0`. For `terraform-plan` and `terraform-apply`: the folders this commit changed |
| `folder`, `state`, `environment`, `var`, `var-file`, `send` | For `terraform-plan` and `terraform-apply`. `folder` and `state` (the state's name, such as `ring0-*`) take only the folders you name, one per line, and `environment` only its own. `var` takes `NAME=VALUE` lines and `var-file` values files, for this commit's run. `send: true` sends the folders from this job's checkout, with the files your build made |
| `plan-file`, `folder`, `environment` | For `terraform-check`: the file `terraform plan -out` wrote, the one folder it is of, from the top of the repository, and the environment it is for |
| `comment`, `summary`, `detailed-exitcode` | For `plan`: leave the plan as a pull request comment (`auto`, `github` or `none`), show it on the job summary (`auto` or `none`), and use the exit codes 40, 41 and 42 (on by default: 40 and 41 keep the step green while `allow-exit-codes` is empty, so only 42 fails it). `comment` also sets whether `preview-up` leaves the preview's address on the pull request, and whether `preview-close` updates that comment |
| `review-plan` | For `apply`: the plan must be read and approved by a person before it applies |
| `approval-window` | How long a change may wait for a person: `90m`, `2h`, `1d`, from 5 minutes to 90 days. For deploy, redeploy, stack-deploy, release, release-promote, release-rollback, release-retry, migrate, apply, preview-up, environment-promote, destroy-request and job-run |
| `preview-key`, `stack-file`, `stack-set`, `ttl` | For `preview-up` and `preview-close`: the key (`pr-<number>` by default), a stack file or a Solution id to deploy, and how long the preview lives (`48h`, `2d`) |
| `images` | For `preview-up`: the image each member role runs, one `role=image` per line (by digest, or by tag), so the stack file stays as it is. A tag gets a warning: it can change under you |
| `timeout-seconds` | For `migrate`: how long the migration may run. For `job-run`: how long the job may run |
| `commit-status`, `status-context` | Report the outcome as a status on the commit this job builds (`deploy`, `redeploy`, `stack-deploy`, `release`, `release-rollback`, `release-retry`, `apply`, `migrate`, `environment-promote`, `plan` and `preview-up`), with an optional name suffix. Where the SpokeOps GitHub app covers the repository, it posts a check run with the plan's summary and keeps the pull request comment, and the log says "SpokeOps posts this plan's check on GitHub." |
| `name`, `kind`, `value` | For `value-set`: the value's name in Variables & Secrets, `secret` (the default), `variable` or `key-vault-reference`, and the value, passed from a secret. For `value-delete`: the name |
| `job-sql-file`, `job-write`, `job-command`, `job-args`, `job-env`, `job-secret-env`, `job-checks`, `job-run-as` | For `job-run`: the SQL file to run on a database (read-only unless `job-write` is true), or the command, arguments, non-secret `KEY=value` lines and `NAME=ENTRY` lines from Variables & Secrets for `image`, or addresses to check, one per line. `job-run-as` names the app whose identity the job uses. Give `instance` or `spoke` |
| `require-published` | For `outputs`: names that must be part of the blueprint's published contract. The step fails with exit 4 if one is not |
| `wait`, `wait-through-approval`, `timeout-minutes` | Waiting. `wait` defaults to true, the timeout to 60 minutes. `terraform-check` waits 30 when it is 60 |
| `propose-if-required` | Open a change when policy requires one |
| `idempotency-key` | Override the derived key |
| `allow-exit-codes` | Exit codes to treat as success, such as `4` on a preview close that may find no preview |
| `follow-logs`, `strict` | Print each run's events and Terraform's own output in the job log, in a group per step; exit 13 when an applied run carries cautions or a plan could not cover every change |
| `auth`, `client-id`, `tenant-id`, `identity`, `api-base` | Sign-in and address. `auth` defaults to `github-oidc` |
| `args` | Extra CLI arguments, split like a shell line and never run by a shell |

Every input reaches the CLI through `env:` and is read as `INPUT_<NAME>`. No input is written into a shell line, so a branch name or a pull request title cannot become a command.

A pipeline can't destroy or approve, so the Action offers neither. `command: destroy-request` asks for a removal with `instance`, or with `base-name` and `spoke`, and a person approves it in the portal. `args` carries `--policy cascade`, `--note` and `--ack`. Signed in as yourself, the CLI's own `destroy` and `run approve` still work.

## Outputs

`exit-code`, `result`, `code`, `deployment-id`, `proposal-id`, `cascade-id`, `migration-id`, `job-id`, `outcome-json` and `outputs-json`. `plan` and `apply` also set `plan-id`, `plan-json`, `apply-needs` and `changes`. `stack-get` sets `stack-json`: the members of the stack, their inputs by name (never a secret's value) and the sha of the stack's export. The release commands set `rolled-back` and `health` (`verified`, `unverified` or `failed`). `preview-up` sets `preview-url`, the first address the live preview's members publish, and `preview-json`. `terraform-check` sets `passed`, `true` or `false` however the step ends.

## Exit codes

The step fails on any code that is not 0, except a plan's 40 and 41 while `allow-exit-codes` is empty: a plan reads the detailed exit codes by default, and only 42 fails it. A plan step that sets `allow-exit-codes` for another reason lists 40 and 41 in it too, or a plan with changes fails the step (from 1.11.0, which turned the detailed exit codes on). With `strict: "true"`, a caution or an incomplete plan exits 13.

| Code | Meaning |
|---|---|
| 0 | Applied, destroyed or released (SpokeOps let go of it and deleted nothing in Azure), or the request was accepted without waiting. Also a run a newer commit of the same file replaced before it applied (`SUPERSEDED_BY_NEWER_COMMIT`): the newer run carries on |
| 1 | CLI or contract error |
| 2 | Usage error |
| 3 | Sign-in or access refused |
| 4 | Request refused, or a run SpokeOps refused before it applied anything: a change the platform holds back, or one a preflight check refused (`outcome-json` `failureClass` `refused_before_apply` or `preflight`). Also an `apply` whose resource has a run that waits for approval, or a newer pipeline run already applied another version of this file (start a new run of an older commit to apply it). Also a merge apply whose own plan differs from the plan its pull request showed (`STACK_PLAN_DIFFERS`: it waits for Approve & Apply in the portal), and a locked setting or a stack requirement a door refused (`SETTING_IMMUTABLE`, `STACK_REQUIREMENTS`: the log says each issue) |
| 5 | Service unavailable after retries, or an `apply` whose resource still had a run going when `timeout-minutes` ran out. Behind a SpokeOps hub firewall, turn on Azure DevOps agents or GitHub Actions runners on the hub |
| 10 | Run didn't finish. Also a run whose Terraform state stayed locked past its wait (`RUN_STATE_LOCKED`): the log says the lock's words, and nothing is sent again |
| 11 | Canceled, or the job was canceled: the step asked SpokeOps to cancel the runs, cascade or migration it started |
| 12 | Held by SpokeOps. Also two applies of one file that met at once, so nothing ran: the step sends the file again |
| 13 | Health check didn't pass, and nothing was put back: also a release whose put-back failed (`failureClass` `release_restore_failed`) |
| 14 | Rejected. On `terraform-check`, also a change that was withdrawn or that a newer plan replaced |
| 15 | Expired: nobody approved before the approval window closed |
| 16 | Rolled back: the new image didn't pass its health check and SpokeOps put the one before it back (`rolled-back` is `true`) |
| 17 | Released, but SpokeOps could not check its health (`health` is `unverified`). `allow-unverified: "true"` keeps 0 |
| 20 | Awaiting approval (a run, a plan, a migration or a proposal), or an approved change SpokeOps did not start: a person approves it again or rejects it in the portal, and a wait stops on it even with `wait-through-approval`. A pipeline's run that stops at its plan says why, and its approvers are emailed. An environment's **Applies without a click** lets a pipeline apply there from a branch with no click. An `apply` that waits says "Waiting for Approve & Apply in <environment>" with its link as a warning |
| 21 | Preflight blocked |
| 22 | Change required: a change must be approved, and `propose-if-required` was not set |
| 30 | Timed out while still in progress. On `terraform-check`, nobody approved within `timeout-minutes`: run the job again once it's approved |
| 40 | `plan` or `terraform-plan` with `detailed-exitcode`: changes that apply on their own |
| 41 | `plan` or `terraform-plan` with `detailed-exitcode`: changes that wait for a person, including `applyNeeds` `plan_approval`: nobody need review the change, but its run stops at its plan |
| 42 | `plan` or `terraform-plan` with `detailed-exitcode`: an apply would be refused now. `terraform-check`: one of your team's checks stopped the plan |

When a resource in the file has a run going, `apply` waits for that run and sends the file again, up to `timeout-minutes`, and the log says what it waits for. If that run waits for approval, `apply` stops with exit 4: approve or cancel that run, then run the job again.

When the job is canceled, the step asks SpokeOps to cancel the run, cascade or migration it started, and exits 11. A change that waits for approval is left as it is. Set `args: --no-cancel-on-stop` to leave the run going.

To let a pipeline pass while a person approves, set `allow-exit-codes: "20"` and read the id of what waits: `proposal-id` for a proposal, `deployment-id` for a run or a run stopped at its plan, `migration-id` for a migration, and `job-id` for a job. A later job waits on it with `id` set to that id, `wait-through-approval: "true"` and `command: proposal-wait`, `run-wait`, `migration-wait` or `job-wait`. An approved change SpokeOps did not start waits for a person in the portal, so that wait stops on it again with exit 20.

## Save a value in Variables & Secrets

A job with Deploy access saves the values your deploys read, such as a database password it just made:

```yaml
steps:
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: value-set
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      environment: dev
      name: DB_PASSWORD
      value: ${{ secrets.DB_PASSWORD }}
```

Pass `value` from a secret or a masked output: GitHub shows a plain value in the step's log. The value reaches the CLI through `env:`, never its command line, and the CLI never prints it. With the default kind the step also masks it in the rest of the job's log. `kind: variable` saves a plain variable, and `kind: key-vault-reference` a reference whose value is the secret's URI. For the value every environment uses, leave `environment` out and set `args: --all-environments`. `command: value-delete` with `environment` and `name` deletes one environment's value.

A job saves only in its own environments. The all-environments value, and any Key Vault reference, need a pipeline that can act in every environment. A value SpokeOps made for an app, and an environment whose rules name who changes its values, stay a person's: the step exits 3. Saving a value redeploys nothing: the next deploy reads it.

## Run a job in your network

`job-run` runs a short task where your private resources are, then deletes it: SQL on a database, a command from your own image on an app or in a spoke, or network checks. The job's output lines show in the step's log while it runs:

```yaml
steps:
  - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: job-run
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_DB_INSTANCE_ID }}
      job-sql-file: db/report.sql
```

The SQL runs in a read-only transaction unless `job-write` is true, as an app connected to the database (`job-run-as` picks one when there are several). For a command, give `image` by digest with `job-command`, `job-args`, `job-env` and `job-secret-env`. For network checks, give `job-checks`. A failed job exits 10 and a held one 12. Where the environment's rules ask, the job waits for a person and the step exits 20: read `job-id` and run `command: job-wait` with `id` set to it later. A pipeline cannot approve a job.

The output lines, including any rows a query returns, show in the step's log. If others can read your workflow logs, set `wait: false` and read the job in the portal.

## Migrate, then release

A migration is its own record. Run it, wait for it, then release the image:

```yaml
steps:
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: migrate
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      image: contoso.azurecr.io/orders-migrate@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      image: contoso.azurecr.io/orders@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

For a Container App with migrations on, one release can do both. Give `migrate-commit: ${{ github.sha }}` (or `migrate-image`) beside `image`: the migration runs first, and the image goes live only if it finished. A Web App released through its staging slot (`image` or `swap: true`) and a Function App's package (`package-url`) take `migrate-commit` too: the migration runs before the swap, or before the package is written.

Use `commit: ${{ github.sha }}` instead of `image` to let SpokeOps run the SQL at that commit. When the app's SQL lives in an image, give `sql-image` (the image you just pushed, by digest) instead; when it lives in a Git repository, `source-ref: main` runs the commit `main` points at, unless the app requires a pinned commit. Add `commit-status: "true"` to see the migration on your commit as `spokeops/<environment>/migrate`. In a prod environment the migration, like the release, waits for a person and the step exits 20. To let the job end and carry on later, set `allow-exit-codes: "20"`, read the `migration-id` output, and run `command: migration-wait` with `id: <that id>` in a later job.

## No polling

Set `wait: "false"` and `commit-status: "true"`. SpokeOps posts `spokeops/<environment>/deploy` on the commit of the job (on a pull request, its head commit), pending first and then the result:

```yaml
on:
  pull_request:
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: dev
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: spokeops/spokeops-action@<commit>
        with:
          command: deploy
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          blueprint: bp-container-app
          instance: orders-api
          environment: dev
          spoke: ${{ vars.SPOKEOPS_SPOKE }}
          wait: "false"
          commit-status: "true"
        env:
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_IDENTITY }}
```

For a follow-up step, ask a workspace admin to add a `github_dispatch` target (`spokeops events targets create --kind github_dispatch --repository contoso/orders --event cloud.spokeops.run.finished`). SpokeOps then sends a `repository_dispatch` event of type `spokeops.run.finished` to the default branch, and a workflow can start from it:

```yaml
on:
  repository_dispatch:
    types: [spokeops.run.finished]
jobs:
  after:
    runs-on: ubuntu-latest
    steps:
      - name: Show what SpokeOps reported
        env:
          RESULT: ${{ github.event.client_payload.result }}
          CODE: ${{ github.event.client_payload.code }}
        run: echo "SpokeOps reported $RESULT ($CODE)"
```

The payload holds `eventId`, `workspaceId`, `deploymentId`, `proposalId`, `cascadeId`, `result`, `code`, `environment`, `blueprintId` and `instanceName`. An event about anything but a run, a change proposal or a stack deploy or teardown names it in place of `deploymentId`: `migrationId` for a migration event, `previewKey` for a preview event, `planId` for `spokeops.stackplan.finished`, `instanceId` for `spokeops.drift.detected` (with `environmentId` in place of `proposalId`), `scanId` for `spokeops.posture.changed`, `baseName` in place of `deploymentId` and `path` in place of `proposalId` for `spokeops.stackfile.drifted` (a stack file's resources changed outside Git), and `runnerInstanceId` in place of `proposalId` for `spokeops.runner.credential_expiring` (its `deploymentId` is the runner's latest run). `spokeops.run.superseded` is a run event: a newer commit of a stack file replaced a run that waited for approval. A change SpokeOps set back to approved, because it did not start or was paused before it changed anything, arrives as `spokeops.proposal.decided` with `result` `returned` and the code of what returned it in `code` (null when none was recorded). It is not an approval. The same `result` comes when an approved change waited for its start and the start did not come: `code` is `start_moved` when it still waits and SpokeOps starts it later, and `start_stopped`, or the code of the refusal, when someone has to start it. Commit statuses and events are reported on a best-effort basis: they can arrive late or twice, and the `/api/v1` answer is the one to trust.

## Plan on the pull request, apply on merge

Two workflows. The plan runs on every pull request and is left as one comment that each push updates. The apply runs on merge.

```yaml
on: pull_request
permissions:
  contents: read
  pull-requests: write
  id-token: write
jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
      - uses: spokeops/spokeops-action@<commit>
        with:
          command: plan
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          file: infra/orders.stack.yaml
        env:
          GITHUB_TOKEN: ${{ github.token }}
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PLAN_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PLAN_IDENTITY }}
```

```yaml
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write
jobs:
  apply:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
      - uses: spokeops/spokeops-action@<commit>
        with:
          command: apply
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          file: infra/orders.stack.yaml
          plan-id: auto
          propose-if-required: "true"
          follow-logs: "true"
        env:
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_DEPLOY_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_DEPLOY_IDENTITY }}
```

- The comment needs `GITHUB_TOKEN` in the step's `env` and the job permission `pull-requests: write`. It is found by the marker in its first line, among the comments the token's own user wrote, and updated in place. A failure to post is one warning line and never changes the exit code. The plan also appears on the job's summary page.
- A plan reads the detailed exit codes by default and lets 40 and 41 pass: a plan that a deploy would refuse now exits 42, so the check fails. The plan comment shows the checks' findings and a list-price estimate.
- `plan-id: auto` makes the apply take the plan its pull request made, for the same file bytes. With no such plan the apply is refused (exit 4). A file's plan lasts 7 days. When the run's own plan differs from the one the pull request showed, it waits for Approve & Apply in the portal and the step exits 4.
- The apply step does not accept exit 20: a change that waits for a person ends the job red, so the merge never reads green while it waits. `follow-logs` prints Terraform's own output in the job log.
- The plan and the apply can use one Entra application or one each. With one application, add it on the Pipelines page as the plan pipeline (Plan only) and give it a trusted repository with `refs/pull/*/merge` and Only protected branches cleared. Then add the same application again as the apply pipeline (Deploy), trusting its environment `production` or `refs/heads/main`. Give the application both federated credentials below. SpokeOps then knows which job called. Separate applications are the stronger setup: Entra itself keeps pull request jobs away from the apply's application. An Azure DevOps pipeline keeps an application of its own. If another organization also uses this application, each of its pipelines needs a trusted repository too, or SpokeOps refuses it.
- Give the plan pipeline **Plan only** access, and its application a federated credential with the subject `repo:ORG/REPO:pull_request`. Give the apply pipeline **Deploy** access, and its application the subject `repo:ORG/REPO:environment:production`: GitHub sends that one for a job that names an environment. For a repository created, renamed or transferred since 15 Jul 2026, or one whose owner opted in, GitHub sends `repo:ORG@ORG_ID/REPO@REPO_ID:` in place of `repo:ORG/REPO:`. Entra matches the subject exactly, so create both forms when you're not sure which one GitHub sends. `gh api repos/ORG/REPO` shows the IDs as `owner.id` and `id`.
- In GitHub, limit the production environment to `main` under **Deployment branches and tags**, so only main can sign in as the apply pipeline. Where GitHub has no such setting, as on a private repository on GitHub Free, give the apply pipeline a trusted repository with `refs/heads/main` under **Branches and tags** and **Only protected branches** off, so SpokeOps refuses a call from any other branch.
- A pull request job runs on `refs/pull/<number>/merge`, which GitHub does not protect. So when the plan pipeline lists trusted repositories, its entry needs `refs/pull/*/merge` under **Branches and tags**, with **Only protected branches** off.
- A removal in the file always waits for an organization admin, so `apply` exits 20 with a `proposal-id`.
- `command: stack-export` with `spoke` and `base-name` writes the file for a deployed stack to the path in `file`, or prints it to the step's log without `file`. It is not a step output.
- **Never use `pull_request_target` and check out the pull request's code.** That event runs with the base repository's secrets and token, so code from a fork would run with them. Use `pull_request`. A pull request from a fork gets no OIDC token from GitHub, so the step cannot sign in to SpokeOps (exit 3) and no plan runs. To plan a fork's change, push its branch to this repository and open the pull request from there.

## Plan and apply your own Terraform folders

For the folders SpokeOps runs in this repository. Under a folder you took over, **Open a pull request…** adds these two steps with your workspace filled in.

```yaml
# On the pull request, as the plan pipeline (Plan only)
- uses: spokeops/spokeops-action@<commit>
  with:
    command: terraform-plan
    workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
    changed-only: "true"
# On the merge, as the apply pipeline (Deploy)
- uses: spokeops/spokeops-action@<commit>
  with:
    command: terraform-apply
    workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
    changed-only: "true"
    environment: prod
    propose-if-required: "true"
```

- The plan names each folder with what would change in Azure, on the pull request and the job's summary. It exits 0, 40, 41 or 42 as `plan` does.
- The apply runs the folders in the order they need each other. When one fails, the ones after it don't start and the step names them. A change that waits for a person exits 20.
- A folder a terminal sent has no repository SpokeOps can open. Run `terraform init` and your build in the job, then use `send: true` on both steps.

## Approve your own Terraform plan

Keep your pipeline and let your team approve what it applies. Add one step between plan and apply. The **Set up** tab of a Plan only pipeline writes this job with your names filled in.

```yaml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  terraform:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
      pull-requests: write
    defaults:
      run:
        working-directory: infra/orders
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
      # Here: setup-terraform with terraform_wrapper false, and your own sign-in to Azure
      - run: terraform init -input=false
      - run: terraform plan -input=false -out=tfplan
      - id: check
        uses: spokeops/spokeops-action@<commit>
        with:
          command: terraform-check
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          plan-file: infra/orders/tfplan
          folder: infra/orders
          environment: prod
        env:
          GITHUB_TOKEN: ${{ github.token }}
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PLAN_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PLAN_IDENTITY }}
          ARM_CLIENT_ID: ${{ vars.TERRAFORM_CLIENT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ vars.TERRAFORM_SUBSCRIPTION_ID }}
      - if: steps.check.outputs.passed == 'true' && github.event_name != 'pull_request'
        run: terraform apply -input=false tfplan
```

- Secret values are hidden on your runner. The rest of the plan's changes goes to SpokeOps, which judges it and opens a change for your team.
- On a pull request the step comments the plan and ends. `passed` is `false`.
- On main the job waits up to 30 minutes. Approve before the merge and main goes on at once.
- Put the `if` on every step that applies: `passed` is `true` only for a plan without changes or one that may go on.
- One job for each folder and environment.
- `ARM_CLIENT_ID` is the app that applies: SpokeOps knows its changes in Azure by it.
- `ARM_SUBSCRIPTION_ID` is where it applies: the rules of its environment and Azure Policy there count.
- The pipeline needs a trusted repository, with **Only protected branches** off and `refs/pull/*/merge` and `refs/heads/main` under its **Branches and tags**.
- Give pull requests an Azure sign-in that can't change resources.
- The job signs in to SpokeOps on pull requests and on main, so the plan pipeline's application needs a federated credential for each. **Set up** writes both.
- A plan that isn't the approved one asks again, and the log names up to five resources that differ.
- A required `spokeops/` status waits for an approval in SpokeOps. A review counts at the merge, so leave that status optional if reviews approve your plans.
- For OpenTofu, set `args: --terraform tofu`.

## Approval windows and the job's attestation

Set `approval-window: 4h` to give a change that waits for a person less time than the workspace allows. When the window closes, the proposal, plan or migration closes and the step exits 15.

With `id-token: write`, the Action also asks GitHub for a second token, minted for SpokeOps' own audience, and sends it with every call. SpokeOps records the repository, ref, commit, workflow and run behind the call, and a pipeline identity that lists the repositories it trusts requires it. The token used to sign in is a different one and never goes to SpokeOps. On GitHub Enterprise Server the Action asks the same way, and SpokeOps knows the server by the issuer your identity trusts. A server takes `actions/checkout` from its own copy first, and that copy may have no v6. On such a server, use `actions/checkout@v4` in the workflows here: the Set up tab writes v4 for a server's repository.

## Release without an image

A Web App with a staging slot can take its code from your pipeline. Deploy to the slot, then swap it into production once SpokeOps has checked its health:

```yaml
steps:
  - uses: azure/login@v3
    with:
      client-id: ${{ vars.AZURE_CLIENT_ID }}
      tenant-id: ${{ vars.AZURE_TENANT_ID }}
      subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
  - uses: azure/webapps-deploy@v3
    with:
      app-name: orders-web
      slot-name: staging
      package: ./publish
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      swap: "true"
```

A Web App on blueprint version 2.16.1 or later takes no publish profile on the app or its staging slot, so the deploy step signs in with `azure/login` and OpenID Connect, as above. A row in **CI/CD principals** on the app's form lets its identity deploy.

A Web App container or a GitOps app releases by image digest, as in the section above. In a prod environment a swap waits for a person and the step exits 20.

A Container App release by digest goes live behind a health check. When the new image fails it, SpokeOps puts the image before it back and the step exits 16 (`rolled-back` is `true`). When the release went through but SpokeOps could not check its health, the step exits 17; set `allow-unverified: "true"` to pass it. To go back by hand, run `command: release-rollback` with `instance` (and `release-id` for a release other than the newest, `rollback-to` for an earlier image). `command: release-retry` with `release-id` sends a failed release again; a Projects delivery whose build failed starts again from the build. The first release from a pipeline moves the app's Image deployed by to Your pipeline, and the log says so. A release that runs Terraform (lane `apply`) puts no bad image back, and the log warns.

A Function App can also take a package by address, with no slot step of your own:

```yaml
steps:
  - uses: spokeops/spokeops-action@<commit>
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_FUNCTION_INSTANCE_ID }}
      package-url: https://contoso.blob.core.windows.net/releases/orders-1.4.2.zip
      package-sha256: ${{ needs.build.outputs.package_sha256 }}
```

Give exactly one of `image`, `swap` and `package-url`. The address carries no password, signature or query: SpokeOps reads the package with the app's own identity and refuses it if the digest does not match.

## Preview environments

One preview per pull request, created when it opens or changes and closed when it closes. SpokeOps tears a preview down itself when its time runs out, and a pipeline never destroys anything. An organization admin allows previews on chosen spokes first. On a workspace connected through Azure Lighthouse only, previews run on your private network, and machines inside it can open them. For public previews behind Entra sign-in, grant Directory consent in Settings > Azure.

**Never use `pull_request_target` and check out the pull request's code**, for the reason above.

`commit-status: "true"` sends the pull request's commit with the preview, so SpokeOps can say which commit each preview runs, keep its comment on the pull request current, and mark it ended when the preview is torn down.

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
permissions:
  contents: read
  pull-requests: write
  id-token: write
jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
      - if: github.event.action != 'closed'
        uses: spokeops/spokeops-action@<commit>
        with:
          command: preview-up
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          stack-file: infra/orders.stack.yaml
          spoke: ${{ vars.SPOKEOPS_PREVIEW_SPOKE }}
          ttl: 48h
          commit-status: "true"
        env:
          GITHUB_TOKEN: ${{ github.token }}
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PREVIEW_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PREVIEW_IDENTITY }}
      - if: github.event.action == 'closed'
        uses: spokeops/spokeops-action@<commit>
        with:
          command: preview-close
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          wait: "false"
          allow-exit-codes: "4"
        env:
          GITHUB_TOKEN: ${{ github.token }}
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PREVIEW_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PREVIEW_IDENTITY }}
```

Previews get a pipeline of their own, with **Deploy** access and only the environment of the preview spoke, because every pull request from a branch in this repository can sign in as it. Give its application the subject `repo:ORG/REPO:pull_request`, or the form with IDs, as for the plan. When it lists trusted repositories, its entry needs `refs/pull/*/merge` and the branch pull requests merge into, such as `refs/heads/main`, under **Branches and tags**, with **Only protected branches** off: a close after a merge runs on that branch. It can share the plan's application: its trusted repository already lists its branches.

`images` runs your build's image for a member role without changing the stack file: one `role=image` line each, from the build step's digests. A push while a preview still deploys replaces that deploy: the step says "A newer commit replaced the deploy in flight." and exits 0, and with `wait` it waits for the newer commit's deploy. `preview-url` is the first address the live preview's members publish.

With `wait` on (the default), `preview-up` also leaves the preview's address on the pull request, in one comment that is updated on every push. Pass `GITHUB_TOKEN` to the step in `env:` and give the job `pull-requests: write`. A refusal from GitHub is one warning and never changes the exit. Set `comment: none` to leave it out. `approval-window` shortens the approval a preview opens when policy asks a person.

The key is `pr-<number>`, read from the pull request (`GITHUB_REF` is `refs/pull/<number>/merge`); `preview-key` overrides it. Each `preview-up` on the same key updates the preview and moves its end forward. Closing a preview that does not exist exits 4, which `allow-exit-codes: "4"` accepts. `preview-close` updates the same comment to say the preview is ending, so its step needs `GITHUB_TOKEN` too. With `wait: "true"` it waits for the teardown and then says the preview ended: 0 when torn down, 12 when SpokeOps held it, 20 when it waits for a person.

## Verify a webhook

If your own service receives SpokeOps events, check each one with `spokeops webhook verify`, from the same CLI binary the Action downloads. Put the target's signing secret in an environment variable, never on the command line, and pass the message's `webhook-id`, `webhook-timestamp` and `webhook-signature` headers and its body:

```bash
spokeops webhook verify --secret-env SPOKEOPS_WEBHOOK_SECRET --id "$WEBHOOK_ID" --timestamp "$WEBHOOK_TIMESTAMP" --signature "$WEBHOOK_SIGNATURE" < body.json
```

Exit 0 means the message is genuine, and exit 4 means it is not (a wrong signature, or a timestamp more than 300 seconds off; `--tolerance` changes that). Exit 2 means the command was used wrongly, such as an unset secret variable. The Action does not use it.


## License

The files in this repository are licensed under the [Apache License 2.0](LICENSE).

The SpokeOps CLI binary that each release attaches, and that the Action downloads, is not covered by that license. It is SpokeOps software for use with the SpokeOps service. The licenses of the open-source software it contains are in the NOTICES file attached to the same release, and the binary holds the same text.
