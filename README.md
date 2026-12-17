# Shopiqo (`.github`)

Organization-wide public profile, community health files, and reusable GitHub Actions workflows for **[Shopiqo](https://github.com/shopiqo)**.

- **Organization Profile:** [`profile/README.md`](./profile/README.md) (rendered on [github.com/shopiqo](https://github.com/shopiqo))
- **Security Policy:** [`SECURITY.md`](./SECURITY.md) (default policy across public `shopiqo` repositories)
- **Website:** [www.shopiqo.com](https://www.shopiqo.com)
- **System Status:** [status.shopiqo.com](https://status.shopiqo.com)

## Contact

- General &amp; Business Inquiries: [info@shopiqo.com](mailto:info@shopiqo.com)
- Security Reports: [security@shopiqo.com](mailto:security@shopiqo.com)
- Privacy &amp; Legal: [Privacy Policy](https://www.shopiqo.com/en-us/privacy-policy/) · [Imprint](https://www.shopiqo.com/en-us/imprint/)

---

## Reusable GitHub Actions Workflows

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
