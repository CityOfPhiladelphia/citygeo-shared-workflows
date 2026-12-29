# citygeo-shared-workflows

This projects combines some shared Github actions workflows for CityGeo

## Purpose

The purpose of this project is to avoid having to update every project individually in the event that one of the common actions needs to be updated, and to ensure consistency

## Workflows

### Linting / Formatters

#### [shellcheck](.github/workflows/shellcheck.yaml)

Runs [shellcheck](https://github.com/koalaman/shellcheck) on a file or set of files

#### [terraform_fmt](.github/workflows/terraform_fmt.yaml)

Checks that terraform file are formatted according to `terraform fmt` standards

#### [tflint](.github/workflows/tflint.yaml)

Runs [tflint](https://github.com/terraform-linters/tflint) on terraform files

### Testing

#### [terraform_plan](.github/workflows/terraform_plan.yaml)

Executes `terraform plan` and comments on the pull request with the output

### Maintenance

#### [tf_ami_updater.yaml](.github/workflows/tf_ami_updater.yaml)

Scheduled job that checks for new AWS AMIs and creates a pull request with them

### Deployment

#### [terraform_apply](.github/workflows/terraform_apply.yaml)

Executes `terraform apply`

#### [docker_app](.github/workflows/docker_app.yaml)

Builds an app's Docker image and pushes it to ECR in citygeo-main as `citygeo-apps/<repo name>`. The ECR repository is created on the first push. No secrets are needed: the workflow authenticates to AWS with GitHub OIDC.

- **Pull requests:** every push builds and pushes a dev image tagged `pr-<PR number>-<commit>`, deleted after 14 days. One comment on the PR shows the build status, the image name, and suggested versions for the next release. PRs from forks only build.
- **Releases:** pushing a tag `vX.Y.Z` on a commit in the default branch publishes `X.Y.Z`. Create one as a GitHub release, or with `git tag v1.2.3 && git push origin v1.2.3`. Published versions can't be replaced.

```yaml
on:
  pull_request: {}
  push:
    tags:
      - "v*"

# No GITHUB_TOKEN access unless a job asks for it
permissions: {}

jobs:
  image:
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/docker_app.yaml@main
    permissions:
      contents: read
      id-token: write
      pull-requests: write
    with:
      platforms: linux/amd64,linux/arm64 # optional, defaults to linux/amd64
      # context: .                       # optional
      # dockerfile: path/to/Dockerfile   # optional, defaults to Dockerfile in the context
```

Outputs: `published` (`'true'` when a release was published), `image` and `tag`.

#### [git_deploy_dev](.github/workflows/git_deploy_dev.yaml), [git_deploy_dev_dispatch](.github/workflows/git_deploy_dev_dispatch.yaml), [git_deploy_dev_welcome](.github/workflows/git_deploy_dev_welcome.yaml)

Adds `/deploy-dev` and `/undeploy-dev` PR comments to a repo that's deployed by syncing a git branch, such as with Flux or Airflow's git-sync. They deploy one PR at a time to dev. See [docs/git-deploy-dev](docs/git-deploy-dev/README.md) for how it works and how to set it up.

#### [trigger_renovate](.github/workflows/trigger_renovate.yaml)

Asks citygeo-renovate to run now on one repo, e.g. after publishing an image, instead of waiting for its schedule. Needs the citygeo-bot GitHub App's secrets:

```yaml
jobs:
  trigger_renovate:
    uses: CityOfPhiladelphia/citygeo-shared-workflows/.github/workflows/trigger_renovate.yaml@main
    with:
      target_repo: "CityOfPhiladelphia/citygeo-variety-apps"
    secrets:
      CITYGEO_BOT_GH_APP_ID: ${{ secrets.CITYGEO_BOT_GH_APP_ID }}
      CITYGEO_BOT_GH_APP_PRIVATE_KEY: ${{ secrets.CITYGEO_BOT_GH_APP_PRIVATE_KEY }}
```
