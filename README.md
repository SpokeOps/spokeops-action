# SpokeOps GitHub Action

Run a SpokeOps deploy, redeploy, release, migration, architecture plan or apply, preview environment, wait, approve or outputs read from a workflow. The Action signs in with your workflow's OIDC token, so no secret is stored.

This is version 1.10.0, for the `/v1` contract 1.10.0.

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
      - uses: spokeops/spokeops-action@v1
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

`SPOKEOPS_IDENTITY` is the Registration ID on the pipeline's Set up tab, after you add it with Add a pipeline on the Pipelines page. The client id and tenant id belong to the Entra application you registered. You can pass them as `client-id`, `tenant-id` and `identity` inputs instead of environment variables.

`spoke` is the inventory id of the spoke the deploy lands in, and `environment` is the environment it counts as. They are the `/v1` deploy body's `targetSpokeInventoryId` and `environment`. Keep the spoke id in a repository variable, here `SPOKEOPS_SPOKE`.

You can also copy a released version of the Action into `.github/actions/spokeops/` and use `uses: ./.github/actions/spokeops`. It downloads and checks the CLI binary the same way. To download from your own copy of the release, set `SPOKEOPS_DOWNLOAD_BASE` to an https folder that holds its files. The sha256 check still applies.

## Inputs

| Input | Meaning |
|---|---|
| `command` | `deploy`, `redeploy`, `destroy`, `stack-deploy`, `run-wait`, `proposal-wait`, `cascade-wait`, `outputs`, `approve-run`, `cancel-run`, `release`, `release-promote`, `migrate`, `migration-wait`, `plan`, `apply`, `stack-export`, `stack-get`, `preview-up`, `preview-close` or `environment-promote` |
| `workspace` | Workspace id (or set `SPOKEOPS_WORKSPACE`) |
| `blueprint`, `environment`, `spoke` | For `deploy`. `spoke` also for `stack-deploy`; `blueprint` and `environment` do nothing there. For `environment-promote`, `environment` is where the instance is promoted to and `spoke` the target spoke |
| `instance` | `deploy`: the instance name. `redeploy`, `destroy`, `outputs`, `release`, `release-promote`, `environment-promote`, `migrate`: the instance id. `stack-export`: an instance id, to write its instance file instead of an architecture file |
| `inputs`, `inputs-file` | Blueprint inputs, one `key=value` per line, or a JSON file |
| `advanced-variables` | For `deploy` and `redeploy`: module variables the blueprint form does not show, one `NAME=JSON` per line. On `redeploy`, `NAME=null` removes one |
| `id` | The run, proposal, cascade or migration id for the wait, approve and cancel commands |
| `stack-set`, `base-name` | For `stack-deploy`: the id of the curated Solution to deploy, and the architecture's base name. `base-name` also names the architecture for `stack-export` and `stack-get` (with `spoke`, the spoke's name or id) |
| `confirm-name` | For `destroy` |
| `image`, `traffic`, `label` | For `release`: the image by digest, `all` or `hold`, and a name for a held release. For `migrate`, `image` is your own migration image |
| `swap` | For `release`: swap the staging slot into production instead of naming an image. Not with `image` |
| `package-url`, `package-sha256` | For `release` to a Function App: the https address of the package (no password, signature or query) and its SHA-256, instead of `image` or `swap`. Give exactly one of the three |
| `migrate-commit`, `migrate-image` | For `release` with `image`: run a migration first, from the SQL at this commit or from your own migration image. The image goes live only if it finished. `migration-command`, `migration-args`, `migration-env` and `timeout-seconds` describe the migration image |
| `release-id` | For `release-promote`: the run id the release returned |
| `commit` | For `migrate`: the commit whose SQL SpokeOps runs. Give this or `image` |
| `migration-command`, `migration-args`, `migration-env` | For `migrate` with `image` (and `release` with `migrate-image`): the command and the arguments, one per line, and non-secret `KEY=value` lines |
| `file`, `base-name-override`, `plan-id` | For `plan` and `apply`: the architecture file to read, a base name that replaces the file's own, and (for `apply`) the plan a person read |
| `comment`, `summary`, `detailed-exitcode` | For `plan`: leave the plan as a pull request comment (`auto`, `github` or `none`), show it on the job summary (`auto` or `none`), and use the exit codes 40, 41 and 42. `comment` also sets whether `preview-up` leaves the preview's address on the pull request |
| `review-plan` | For `apply`: the plan must be read and approved by a person before it applies |
| `approval-window` | How long a change may wait for a person: `90m`, `2h`, `1d`, from 5 minutes to 90 days. For deploy, redeploy, stack-deploy, release, release-promote, migrate, apply, preview-up and environment-promote |
| `preview-key`, `stack-file`, `stack-set`, `ttl` | For `preview-up` and `preview-close`: the key (`pr-<number>` by default), an architecture file or a Solution id to deploy, and how long the preview lives (`48h`, `2d`) |
| `timeout-seconds` | For `migrate`: how long the migration may run |
| `commit-status`, `status-context` | Report the outcome as a status on the commit this job builds (`deploy`, `redeploy`, `stack-deploy`, `release`, `apply`, `migrate` and `environment-promote`), with an optional name suffix |
| `require-published` | For `outputs`: names that must be part of the blueprint's published contract. The step fails with exit 4 if one is not |
| `wait`, `wait-through-approval`, `timeout-minutes` | Waiting. `wait` defaults to true, the timeout to 60 minutes |
| `propose-if-required` | Open a proposal when policy requires one |
| `idempotency-key` | Override the derived key |
| `allow-exit-codes` | Exit codes to treat as success, such as `20` |
| `auth`, `client-id`, `tenant-id`, `identity`, `api-base` | Sign-in and address. `auth` defaults to `github-oidc` |
| `args` | Extra CLI arguments, split like a shell line and never run by a shell |

Every input reaches the CLI through `env:` and is read as `INPUT_<NAME>`. No input is written into a shell line, so a branch name or a pull request title cannot become a command.

## Outputs

`exit-code`, `result`, `code`, `deployment-id`, `proposal-id`, `cascade-id`, `migration-id`, `outcome-json` and `outputs-json`. `plan` and `apply` also set `plan-id`, `plan-json`, `apply-needs` and `changes`. `stack-get` sets `stack-json`: the members of the architecture, their inputs by name (never a secret's value) and the sha of the architecture's export.

## Exit codes

The step fails on any code that is not 0. With `plan` and `detailed-exitcode: "true"`, 0 means no changes, so add the codes you accept to `allow-exit-codes`. The `strict` behaviour is on the CLI (`args: --strict`): a caution or an incomplete plan then exits 13.

| Code | Meaning |
|---|---|
| 0 | Applied, destroyed or released (SpokeOps let go of it and deleted nothing in Azure), or the request was accepted without waiting |
| 1 | CLI or contract error |
| 2 | Usage error |
| 3 | Sign-in or access refused |
| 4 | Request refused, or a run SpokeOps refused before it applied anything: a change the platform holds back, or one a preflight check refused (`outcome-json` `failureClass` `refused_before_apply` or `preflight`) |
| 5 | Service unavailable after retries |
| 10 | Run failed |
| 11 | Canceled |
| 12 | Held by SpokeOps |
| 13 | Health check failed |
| 14 | Rejected |
| 15 | Expired: nobody approved before the approval window closed |
| 20 | Awaiting approval (a run, a plan, a migration or a proposal), or an approved change SpokeOps did not start: a person approves it again or rejects it in the portal, and a wait stops on it even with `wait-through-approval` |
| 21 | Preflight blocked |
| 22 | Proposal required |
| 30 | Timed out while still in progress |
| 40 | `plan` with `detailed-exitcode`: changes that apply on their own |
| 41 | `plan` with `detailed-exitcode`: changes that wait for a person |
| 42 | `plan` with `detailed-exitcode`: an apply would be refused now |

To let a pipeline pass while a person approves, set `allow-exit-codes: "20"` and read the id of what waits: `proposal-id` for a proposal, `deployment-id` for a run or a run stopped at its plan, and `migration-id` for a migration. A later job waits on it with `id` set to that id, `wait-through-approval: "true"` and `command: proposal-wait`, `run-wait` or `migration-wait`. An approved change SpokeOps did not start waits for a person in the portal, so that wait stops on it again with exit 20.

## Migrate, then release

A migration is its own record. Run it, wait for it, then release the image:

```yaml
steps:
  - uses: spokeops/spokeops-action@v1
    with:
      command: migrate
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      image: contoso.azurecr.io/orders-migrate@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
  - uses: spokeops/spokeops-action@v1
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      image: contoso.azurecr.io/orders@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

For a Container App with migrations on, one release can do both. Give `migrate-commit: ${{ github.sha }}` (or `migrate-image`) beside `image`: the migration runs first, and the image goes live only if it finished.

Use `commit: ${{ github.sha }}` instead of `image` to let SpokeOps run the SQL at that commit. Add `commit-status: "true"` to see the migration on your commit as `spokeops/<environment>/migrate`. In a prod environment the migration, like the release, waits for a person and the step exits 20. To let the job end and carry on later, set `allow-exit-codes: "20"`, read the `migration-id` output, and run `command: migration-wait` with `id: <that id>` in a later job.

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
      - uses: spokeops/spokeops-action@v1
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

The payload holds `eventId`, `workspaceId`, `deploymentId`, `proposalId`, `cascadeId`, `result`, `code`, `environment`, `blueprintId` and `instanceName`. An event about anything but a run, a change proposal or an architecture deploy or teardown names it in place of `deploymentId`: `migrationId` for a migration event, `previewKey` for a preview event, `planId` for `spokeops.stackplan.finished`, `instanceId` for `spokeops.drift.detected` (with `environmentId` in place of `proposalId`) and `scanId` for `spokeops.posture.changed`. A change SpokeOps set back to approved, because it did not start or was paused before it changed anything, arrives as `spokeops.proposal.decided` with `result` `returned` and the code of what returned it in `code` (null when none was recorded). It is not an approval. Commit statuses and events are reported on a best-effort basis: they can arrive late or twice, and the `/api/v1` answer is the one to trust.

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
      - uses: actions/checkout@v6
      - uses: spokeops/spokeops-action@v1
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
      - uses: actions/checkout@v6
      - uses: spokeops/spokeops-action@v1
        with:
          command: apply
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          file: infra/orders.stack.yaml
          propose-if-required: "true"
          allow-exit-codes: "20"
        env:
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_DEPLOY_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_DEPLOY_IDENTITY }}
```

- The comment needs `GITHUB_TOKEN` in the step's `env` and the job permission `pull-requests: write`. It is found by the marker in its first line, among the comments the token's own user wrote, and updated in place. A failure to post is one warning line and never changes the exit code. The plan also appears on the job's summary page.
- SpokeOps takes one pipeline per Entra application, so the plan and the apply each need their own application, with its client id and Registration ID in repository variables, as above.
- Give the plan pipeline **Plan only** access, and its application a federated credential with the subject `repo:ORG/REPO:pull_request`. Give the apply pipeline **Deploy** access, and its application the subject `repo:ORG/REPO:environment:production`: GitHub sends that one for a job that names an environment. For a repository created, renamed or transferred since 15 Jul 2026, or one whose owner opted in, GitHub sends `repo:ORG@ORG_ID/REPO@REPO_ID:` in place of `repo:ORG/REPO:`. Entra matches the subject exactly, so create both forms when you're not sure which one GitHub sends. `gh api repos/ORG/REPO` shows the IDs as `owner.id` and `id`.
- In GitHub, limit the production environment to `main` under **Deployment branches and tags**, so only main can sign in as the apply pipeline. Where GitHub has no such setting, as on a private repository on GitHub Free, give the apply pipeline a trusted repository with `refs/heads/main` under **Branches and tags** and **Only protected branches** off, so SpokeOps refuses a call from any other branch.
- A pull request job runs on `refs/pull/<number>/merge`, which GitHub does not protect. So when the plan pipeline lists trusted repositories, its entry needs `refs/pull/*/merge` under **Branches and tags**, with **Only protected branches** off.
- A removal in the file always waits for an organization admin, so `apply` exits 20 with a `proposal-id`.
- `command: stack-export` with `spoke` and `base-name` writes the file for a deployed architecture to the path in `file`, or prints it to the step's log without `file`. It is not a step output.
- **Never use `pull_request_target` and check out the pull request's code.** That event runs with the base repository's secrets and token, so code from a fork would run with them. Use `pull_request`. A pull request from a fork gets no OIDC token from GitHub, so the step cannot sign in to SpokeOps (exit 3) and no plan runs. To plan a fork's change, push its branch to this repository and open the pull request from there.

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
  - uses: spokeops/spokeops-action@v1
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_INSTANCE_ID }}
      swap: "true"
```

A Web App on blueprint version 2.16.1 or later takes no publish profile on the app or its staging slot, so the deploy step signs in with `azure/login` and OpenID Connect, as above. A row in **CI/CD principals** on the app's form lets its identity deploy.

A Web App container or a GitOps app releases by image digest, as in the section above. In a prod environment a swap waits for a person and the step exits 20.

A Function App can also take a package by address, with no slot step of your own:

```yaml
steps:
  - uses: spokeops/spokeops-action@v1
    with:
      command: release
      workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
      instance: ${{ vars.ORDERS_FUNCTION_INSTANCE_ID }}
      package-url: https://contoso.blob.core.windows.net/releases/orders-1.4.2.zip
      package-sha256: ${{ needs.build.outputs.package_sha256 }}
```

Give exactly one of `image`, `swap` and `package-url`. The address carries no password, signature or query: SpokeOps reads the package with the app's own identity and refuses it if the digest does not match.

## Preview environments

One preview per pull request, created when it opens or changes and closed when it closes. SpokeOps tears a preview down itself when its time runs out, and a pipeline never destroys anything. An organization admin allows previews on chosen spokes first.

**Never use `pull_request_target` and check out the pull request's code**, for the reason above.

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
      - uses: actions/checkout@v6
      - if: github.event.action != 'closed'
        uses: spokeops/spokeops-action@v1
        with:
          command: preview-up
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          stack-file: infra/orders.stack.yaml
          spoke: ${{ vars.SPOKEOPS_PREVIEW_SPOKE }}
          ttl: 48h
        env:
          GITHUB_TOKEN: ${{ github.token }}
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PREVIEW_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PREVIEW_IDENTITY }}
      - if: github.event.action == 'closed'
        uses: spokeops/spokeops-action@v1
        with:
          command: preview-close
          workspace: ${{ vars.SPOKEOPS_WORKSPACE }}
          wait: "false"
          allow-exit-codes: "4"
        env:
          SPOKEOPS_CLIENT_ID: ${{ vars.SPOKEOPS_PREVIEW_CLIENT_ID }}
          SPOKEOPS_TENANT_ID: ${{ vars.SPOKEOPS_TENANT_ID }}
          SPOKEOPS_IDENTITY: ${{ vars.SPOKEOPS_PREVIEW_IDENTITY }}
```

Previews get a pipeline of their own, with **Deploy** access and only the environment of the preview spoke, because every pull request from a branch in this repository can sign in as it. Give its application the subject `repo:ORG/REPO:pull_request`, or the form with IDs, as for the plan. When it lists trusted repositories, its entry needs `refs/pull/*/merge` and the branch pull requests merge into, such as `refs/heads/main`, under **Branches and tags**, with **Only protected branches** off: a close after a merge runs on that branch.

With `wait` on (the default), `preview-up` also leaves the preview's address on the pull request, in one comment that is updated on every push. Pass `GITHUB_TOKEN` to the step in `env:` and give the job `pull-requests: write`. A refusal from GitHub is one warning and never changes the exit. Set `comment: none` to leave it out. `approval-window` shortens the approval a preview opens when policy asks a person.

The key is `pr-<number>`, read from the pull request (`GITHUB_REF` is `refs/pull/<number>/merge`); `preview-key` overrides it. Each `preview-up` on the same key updates the preview and moves its end forward. Closing a preview that does not exist exits 4, which `allow-exit-codes: "4"` accepts. `preview-close` with `wait: "true"` waits for the teardown: 0 when torn down, 12 when SpokeOps held it, 20 when it waits for a person.

## Verify a webhook

If your own service receives SpokeOps events, check each one with `spokeops webhook verify`, from the same CLI binary the Action downloads. Put the target's signing secret in an environment variable, never on the command line, and pass the message's `webhook-id`, `webhook-timestamp` and `webhook-signature` headers and its body:

```bash
spokeops webhook verify --secret-env SPOKEOPS_WEBHOOK_SECRET --id "$WEBHOOK_ID" --timestamp "$WEBHOOK_TIMESTAMP" --signature "$WEBHOOK_SIGNATURE" < body.json
```

Exit 0 means the message is genuine, and exit 4 means it is not (a wrong signature, or a timestamp more than 300 seconds off; `--tolerance` changes that). Exit 2 means the command was used wrongly, such as an unset secret variable. The Action does not use it.


## License

The files in this repository are licensed under the [Apache License 2.0](LICENSE).

The SpokeOps CLI binary that each release attaches, and that the Action downloads, is not covered by that license. It is SpokeOps software for use with the SpokeOps service. The licenses of the open-source software it contains are in the NOTICES file attached to the same release, and the binary holds the same text.
