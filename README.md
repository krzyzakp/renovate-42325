# 42325

Reproduction for [Add possibility to update dependencies of local chart](https://github.com/renovatebot/renovate/discussions/42327)


## Current behavior

Dependenies of local charts are skip with reason `local-chart`
```
      {
        "datasource": "helm",
        "deps": [
          {
            "depName": "mimir",
            "packageName": "mimir",
            "skipReason": "local-chart",
            "updates": []
          }
        ],
        "packageFile": "apps/mimir/helmfile.yaml"
      },
```

## Expected behavior

Dependencies are checked and updated if needed.

## Link to the Renovate issue or Discussion

https://github.com/renovatebot/renovate/discussions/42325
