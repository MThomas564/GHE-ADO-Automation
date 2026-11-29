# GHE-ADO-Automation

Connecting GitHub Enterprise (GHE) and Azure DevOps (ADO) without Personal Access Tokens. GHE handles CI and triggers an ADO pipeline, which pulls the release back from GHE and deploys it.

The background and reasoning are in [Connecting Azure DevOps and GitHub Enterprise Without PATs](https://matthewthomas.cloud/posts/ado-ghe-automation-without-pats/).

| Direction | Authentication |
| --- | --- |
| GHE to ADO | Microsoft Entra app registration (client ID and secret) |
| ADO to GHE | GitHub App installation token, scoped to one repository with read access to contents |

## What's here

| Path | Runs in | Purpose |
| --- | --- | --- |
| `.github/actions/ado-auth/action.yml` | GitHub Actions | Composite action that gets an Entra access token for ADO |
| `.github/workflows/trigger-ado.yml` | GitHub Actions | Reusable workflow that gets the token and triggers an ADO pipeline |
| `ado/templates/fetch-ghe-release.yml` | Azure Pipelines | Stage template that downloads release assets from GHE and publishes them as a pipeline artifact |
| `ado/example/deploy.yml` | Azure Pipelines | Example pipeline using the template, with Dev, Test and Prod stages |

These are sanitised samples. Read them through and change them to suit your environment before using them.

## GHE to ADO

### Setup

1. Create an app registration in Microsoft Entra ID and add a client secret.
2. Add the app to your ADO organisation with Basic access.
3. In ADO, give it permission to view and queue the pipelines it needs to trigger.
4. In your GHE organisation, add the following.

| Name | Type | Value |
| --- | --- | --- |
| `AZURE_TENANTID` | Variable | Entra tenant ID |
| `AZURE_DEVOPS_CLIENTID` | Variable | App registration client ID |
| `AZURE_DEVOPS_SECRET` | Secret | App registration client secret |

5. Copy the action and workflow into a repository in your organisation, and change the `uses` path in `trigger-ado.yml` to point at it. The path expects a `v1` tag. If the repository is private or internal, allow other repositories to access its actions and workflows in its Actions settings.

### Usage

```yaml
jobs:
  deploy:
    needs: release
    uses: MThomas564/GHE-ADO-Automation/.github/workflows/trigger-ado.yml@v1
    with:
      azure-devops-project-url: https://dev.azure.com/contoso/Payments
      azure-pipeline-name: payments-api-deploy
      artefact-name: payments-api.zip
      tag: ${{ needs.release.outputs.tag }}
      version: ${{ needs.release.outputs.version }}
    secrets: inherit
```

| Input | Required | Description |
| --- | --- | --- |
| `azure-devops-project-url` | Yes | URL of the ADO project |
| `azure-pipeline-name` | Yes | Name of the pipeline to trigger |
| `artefact-name` | Yes | Name of the release asset to deploy |
| `tag` | Yes | Release tag |
| `version` | Yes | Release version |
| `migrations-artefact-name` | No | Name of an EF Core migrations bundle asset |

The token is passed to [Azure/pipelines](https://github.com/Azure/pipelines) through `azure-devops-token`. That action describes the input as a PAT, but it also works with an Entra access token.

## ADO to GHE

### Setup

1. Create a GitHub App with read only access to **Contents**. GitHub adds read access to metadata automatically.
2. Install it on the organisation, for the repositories you want to deploy.
3. Generate a private key for the app.
4. In each ADO project that deploys this way, create a variable group called `ghe-automation`.

| Name | Secret | Value |
| --- | --- | --- |
| `GHE_APP_CLIENT_ID` | No | GitHub App client ID |
| `GHE_APP_PRIVATE_KEY` | Yes | Contents of the private key PEM file |

5. Put the template in an Azure Repos repository, and update `resources.repositories` in your pipeline to match.

### Template parameters

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| `gheHost` | Yes | | Your GHE domain, such as `subdomain.ghe.com` |
| `gheRepository` | Yes | | Repository to download from, as `owner/repo` |
| `dependsOn` | No | `[]` | Stages to run before this one |
| `artifactName` | No | `github-release` | Name of the published pipeline artifact |
| `includeMigrations` | No | `false` | Also download the EF Core migrations bundle |

`gheHost` and `gheRepository` have no defaults on purpose. Set them in the pipeline YAML so they can't be changed when a run is queued.

The template is written for GHE.com and calls `https://<gheHost>/api/v3`. GitHub's documentation gives `api.<subdomain>.ghe.com` as the API host, but the plain domain with `/api/v3` works for us. It won't work against github.com without changing the API base URL.

### Pipeline variables

The template reads `tag`, `version` and `artefact-name`, plus `migrations-artefact-name` when `includeMigrations` is on. The GHE workflow passes these in when it triggers the pipeline.

If your ADO organisation or project [limits which variables can be set at queue time](https://learn.microsoft.com/azure/devops/pipelines/security/inputs?view=azure-devops#variables), define them on the pipeline and allow them to be overridden.

### Using the example pipeline

Before running `ado/example/deploy.yml`:

- set `gheHost` and `gheRepository`
- set `azureSubscription` on each deployment task
- add an `AzWebApp` variable with the name of the web app
- check the `dev`, `test` and `prod` environments, along with their approvals and checks
- if you change `artifactName`, update `_packagePath` to match

Versions containing `-rc.` are deployed to Dev only.

## Security notes

- The client secret expires, so give someone ownership of rotating it.
- A reusable workflow isn't a security boundary. Any workflow that can read the secret can use it directly, so limit which repositories get it where you can.
- `secrets: inherit` gives the reusable workflow every secret available to the caller. Control who can change the workflow and move the `v1` tag.
- The GitHub App private key can access every repository the app is installed on, even though each token the template creates is scoped to one. Limit which pipelines can use the variable group.
- GitHub App private keys don't expire, so rotate and revoke them yourself.
