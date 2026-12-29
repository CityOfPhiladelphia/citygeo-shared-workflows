# Git Deploy Dev

Lets people test a PR in dev before merging it. It works for any repo that's deployed by syncing a git branch, such as with Flux or Airflow's git-sync. Comment on the PR:

- `/deploy-dev` deploys the PR to dev.
- `/undeploy-dev` sets dev back to `main`.

Only users with write access to the repo can run the commands.

## How it works

The dev environment syncs a branch called `deployed-dev` instead of `main`. The workflows keep that branch equal to `main`, plus at most one PR merged in.

The `deploy/dev` label marks which PR is deployed, and works as a lock. While one PR has it, `/deploy-dev` is refused on every other PR in the same repo. The commands only add and remove the label, so changing it by hand does the same thing. The label is created the first time it's needed.

`deployed-dev` is rebuilt when:

- The label is added or removed
- The deployed PR gets a push, is merged, or is closed
- `main` changes

If the PR conflicts with `main`, dev keeps running the previous deployment and the bot comments on the PR.

## Setup

1. Give the repo the `CITYGEO_BOT_GH_APP_ID` and `CITYGEO_BOT_GH_APP_PRIVATE_KEY` secrets.
1. Add the three workflows below and merge them to `main`. That push creates the `deployed-dev` branch.
1. Add a ruleset for `deployed-dev` that restricts creations, updates, deletions, and force pushes, with the citygeo-bot app as the only bypass actor.
1. Point dev at the `deployed-dev` branch, in the Flux GitRepository or the git-sync settings. Do this last, since the branch has to exist first.

### .github/workflows/deploy-dev.yaml

The triggers have to match these, because the jobs check which event started them.

```yaml
---
# Deploys one PR at a time to the dev cluster with /deploy-dev, by pushing it to
# the deployed-dev branch that the dev cluster syncs. See
# https://github.com/CityOfPhiladelphia/citygeo-shared-workflows/blob/main/docs/git-deploy-dev/README.md
name: Deploy Dev

on:
  repository_dispatch:
    types: [deploy-dev-command, undeploy-dev-command]
  pull_request:
    types: [labeled, unlabeled, synchronize, closed]
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy-dev:
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/git_deploy_dev.yaml@main
    secrets:
      CITYGEO_BOT_GH_APP_ID: ${{ secrets.CITYGEO_BOT_GH_APP_ID }}
      CITYGEO_BOT_GH_APP_PRIVATE_KEY: ${{ secrets.CITYGEO_BOT_GH_APP_PRIVATE_KEY }}
```

### .github/workflows/chatops-dispatch.yaml

GitHub only runs this from the default branch, so the commands don't work until it's merged.

```yaml
---
# Turns /<command> PR comments into repository_dispatch events named
# <command>-command, handled in deploy-dev.yaml. Only users with write access
# can run commands.
name: Slash Command Dispatch

on:
  issue_comment:
    types: [created]

# Everything runs as citygeo-bot, so GITHUB_TOKEN needs no access
permissions: {}

jobs:
  slash-command-dispatch:
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/git_deploy_dev_dispatch.yaml@main
    secrets:
      CITYGEO_BOT_GH_APP_ID: ${{ secrets.CITYGEO_BOT_GH_APP_ID }}
      CITYGEO_BOT_GH_APP_PRIVATE_KEY: ${{ secrets.CITYGEO_BOT_GH_APP_PRIVATE_KEY }}
```

### .github/workflows/chatops-welcome.yaml

```yaml
---
name: PR ChatOps Intro
on:
  pull_request:
    types: [opened]

# Everything runs as citygeo-bot, so GITHUB_TOKEN needs no access
permissions: {}

jobs:
  welcome:
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/git_deploy_dev_welcome.yaml@main
    secrets:
      CITYGEO_BOT_GH_APP_ID: ${{ secrets.CITYGEO_BOT_GH_APP_ID }}
      CITYGEO_BOT_GH_APP_PRIVATE_KEY: ${{ secrets.CITYGEO_BOT_GH_APP_PRIVATE_KEY }}
```

## Options

The defaults suit a Flux repo. All inputs are optional:

| Workflow | Input | Default | Use |
| --- | --- | --- | --- |
| `git_deploy_dev`, `git_deploy_dev_welcome` | `target` | `the dev cluster` | What the comments call the dev environment |
| `git_deploy_dev` | `deploy_note` | `Flux picks it up within a few minutes.` | Added to the comment on a newly deployed PR |
| `git_deploy_dev` | `conflict_note` | | Added to the comment on a PR that conflicts with `main` |
| `git_deploy_dev_dispatch` | `extra_commands` | | Other commands to dispatch, one per line without the slash |
| `git_deploy_dev_welcome` | `extra_commands` | | Markdown list items describing those commands |

Each extra command is sent as a `repository_dispatch` event named `<command>-command`, which the repo handles in its own workflow.

For example, an Airflow DAG repo with preview environments would add these to the matching workflows:

```yaml
# deploy-dev.yaml
    with:
      target: Airflow dev
      deploy_note: git-sync picks it up within a few minutes, but Airflow can take a while longer to re-parse changed DAGs.

# chatops-dispatch.yaml
    with:
      extra_commands: |
        deploy-preview
        undeploy-preview

# chatops-welcome.yaml
    with:
      target: Airflow dev
      extra_commands: |
        * `/deploy-preview` - Provisions a preview Airflow environment and deploys this PR to it.
        * `/undeploy-preview` - Deletes this PR's preview environment.
```
