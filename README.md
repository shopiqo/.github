# Reusable Github Actions Workflows

## Examples

### Use custom labels in project

```yaml
name: Sync issue labels

on:
    workflow_dispatch: { }  # Allows manually trigger this workflow
    schedule:
        - cron: "30 5,17 * * *"
    push:
        paths:
            - .github/workflows/sync-labels.yaml
            - .github/labels.yml

jobs:
    labels:
        uses: shopiqo/.github/.github/workflows/sync-labels.yaml@main
        secrets: inherit
        with:
            config-file: |
                https://raw.githubusercontent.com/shopiqo/labels/refs/heads/main/labels.yml
                .github/labels.yml
```
