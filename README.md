# salesforce-template

Template repository for new Salesforce projects.

## Folders

| Path | Purpose |
| --- | --- |
| `force-app/main/default/` | Metadata source |
| `manifest/` | `package.xml` manifests for retrieving and syncing |
| `releases/` | Filled by the release workflow |
| `.github/` | Pull request template and workflows |
| `config/` | Scratch org definition |
| `scripts/` | Sample Apex and SOQL scripts |

## Branch prefixes

`case/`, `clickup/`, `hotfix/`, `chore/`, `sync/`, `project/`, `feature/`

## Retrieve

Retrieve one manifest at a time:

```sh
sf project retrieve start --manifest manifest/code.xml --target-org <alias> --wait 60
```

Manifests: `code.xml`, `automation.xml`, `datamodel.xml`, `ui.xml`, `access.xml`, `analytics.xml` (replace its placeholder names first).
