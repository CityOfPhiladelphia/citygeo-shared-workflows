# Flux Deploy Dev

Lets people test a PR from a Flux GitOps repo in the dev cluster before merging it, by commenting on the PR:

- `/deploy-dev` deploys the PR to dev.
- `/undeploy-dev` sets dev back to `main`.

Only users with write access to the repo can run the commands.

## How it works

The dev cluster syncs a branch called `deployed-dev` instead of `main`. The workflows keep that branch equal to `main`, plus at most one PR merged in.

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
1. Point the dev cluster's Flux source at `refs/heads/deployed-dev`. Do this last, since Flux can't sync a branch that doesn't exist yet.

### .github/workflows/deploy-dev.yaml

The triggers have to match these, because the jobs check which event started them.

```yaml
---
# Deploys one PR at a time to the dev cluster with /deploy-dev, by pushing it to
# the deployed-dev branch that the dev cluster syncs. See
# https://github.com/CityOfPhiladelphia/citygeo-shared-workflows/blob/main/docs/flux-deploy-dev/README.md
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
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/flux_deploy_dev.yaml@main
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
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/flux_deploy_dev_dispatch.yaml@main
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
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/flux_deploy_dev_welcome.yaml@main
    secrets:
      CITYGEO_BOT_GH_APP_ID: ${{ secrets.CITYGEO_BOT_GH_APP_ID }}
      CITYGEO_BOT_GH_APP_PRIVATE_KEY: ${{ secrets.CITYGEO_BOT_GH_APP_PRIVATE_KEY }}
```
