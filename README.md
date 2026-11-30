# Manage Azure Storage CORS Action

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Manage%20Azure%20Storage%20CORS-blue?logo=github)](https://github.com/marketplace/actions/manage-azure-storage-cors)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A GitHub Action to manage CORS (Cross-Origin Resource Sharing) rules for Azure Blob Storage. Perfect for automatically adding CORS rules for preview environments and cleaning them up when environments are deleted.

## Features

- ➕ **Add CORS Rules** - Add new origins to your storage account
- ➖ **Remove CORS Rules** - Clean up CORS rules when environments are deleted
- 🔄 **Safe Consolidation** - At Azure's 5-rule limit, adds the origin to an existing rule with identical settings
- 🛡️ **Safe Removal** - Preserves other CORS rules and restores them if an update fails
- 📊 **Detailed Logging** - Shows current and final CORS configuration

## Prerequisites

- Azure CLI must be installed on the runner
- A storage account key (typically from secrets), **or** an Azure CLI login (e.g. `azure/login` with OIDC) whose identity can list the account's keys

## Quick Start

### Add CORS Rule

```yaml
- name: Add CORS for Preview Environment
  uses: jamesconsultingllc/manage-storage-cors-action@v1
  with:
    action: add
    storage-account: mystorageaccount
    storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
    origin: https://preview-123.azurestaticapps.net
```

### Remove CORS Rule

```yaml
- name: Remove CORS for Preview Environment
  uses: jamesconsultingllc/manage-storage-cors-action@v1
  with:
    action: remove
    storage-account: mystorageaccount
    storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
    origin: https://preview-123.azurestaticapps.net
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `action` | Action to perform: `add`, `remove`, or `prune` | Yes | - |
| `storage-account` | Azure Storage account name | Yes | - |
| `storage-account-key` | Azure Storage account key. If empty, retrieved with the signed-in Azure identity. | No | - |
| `origin` | Origin to add/remove: scheme and host only (trailing slash removed). Required for `add`/`remove`. | No | - |
| `origin-pattern` | `prune` only: glob for origins this workflow manages, e.g. `https://myapp-*.azurestaticapps.net` | No | - |
| `keep-origins` | `prune` only: comma- or newline-separated origins to keep | No | - |
| `methods` | Allowed HTTP methods (space or comma-separated) | No | `DELETE GET HEAD MERGE OPTIONS POST PUT` |
| `allowed-headers` | Allowed headers pattern | No | `*` |
| `exposed-headers` | Exposed headers pattern | No | `*` |
| `max-age` | Max age in seconds for preflight cache | No | `3600` |

### Valid HTTP Methods

The following HTTP methods are valid for Azure Storage CORS (can be space or comma-separated):

`DELETE` `GET` `HEAD` `MERGE` `OPTIONS` `POST` `PUT` `PATCH` `CONNECT` `TRACE`

## Outputs

| Output | Description | Example |
|--------|-------------|---------|
| `cors-updated` | Whether CORS rules were modified | `true` |

## Examples

### Add CORS for Multiple Preview Environments

```yaml
- name: Add CORS Rule
  uses: jamesconsultingllc/manage-storage-cors-action@v1
  with:
    action: add
    storage-account: ${{ vars.STORAGE_ACCOUNT_NAME }}
    storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
    origin: https://${{ steps.deploy.outputs.static_web_app_url }}
```

### Custom Methods and Headers

```yaml
- name: Add Restricted CORS Rule
  uses: jamesconsultingllc/manage-storage-cors-action@v1
  with:
    action: add
    storage-account: mystorageaccount
    storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
    origin: https://myapp.azurestaticapps.net
    methods: 'GET HEAD OPTIONS'
    allowed-headers: 'Content-Type Authorization'
    exposed-headers: 'Content-Length'
    max-age: '7200'
```

### Cleanup on PR Close

```yaml
name: Cleanup Preview Environment

on:
  pull_request:
    types: [closed]

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - name: Determine Preview URL
        id: preview
        run: |
          # Construct preview environment URL
          BRANCH="${{ github.head_ref }}"
          SANITIZED=$(echo "$BRANCH" | sed 's/[^a-zA-Z0-9]//g' | tr '[:upper:]' '[:lower:]')
          echo "url=https://${SANITIZED:0:20}-my-swa.azurestaticapps.net" >> "$GITHUB_OUTPUT"

      - name: Remove CORS Rule
        uses: jamesconsultingllc/manage-storage-cors-action@v1
        with:
          action: remove
          storage-account: ${{ vars.STORAGE_ACCOUNT_NAME }}
          storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
          origin: ${{ steps.preview.outputs.url }}
```

### Complete GitFlow Workflow

```yaml
name: Azure SWA CI/CD

on:
  push:
    branches: [main, develop, 'feature/**']
  pull_request:
    types: [closed]
    branches: [develop]

jobs:
  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Resolve Environment
        id: resolve-env
        uses: jamesconsultingllc/resolve-swa-environment-action@v1

      - name: Build and Deploy
        id: deploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_SWA_TOKEN }}
          deployment_environment: ${{ steps.resolve-env.outputs.target-slot }}
          app_location: "/"
          output_location: "dist"

      - name: Add CORS for Preview Environment
        if: steps.resolve-env.outputs.is-preview == 'true'
        uses: jamesconsultingllc/manage-storage-cors-action@v1
        with:
          action: add
          storage-account: ${{ vars.STORAGE_ACCOUNT_NAME }}
          storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
          origin: https://${{ steps.resolve-env.outputs.target-environment }}-my-swa.azurestaticapps.net

  cleanup:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Resolve Environment
        id: resolve-env
        uses: jamesconsultingllc/resolve-swa-environment-action@v1
        with:
          branch: ${{ github.event.pull_request.head.ref }}

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Find Actual SWA Slot
        id: find-slot
        run: |
          SLOTS=$(az staticwebapp environment list \
            --name my-swa \
            --resource-group my-rg \
            -o json)
          
          PATTERN="${{ steps.resolve-env.outputs.target-environment }}"
          SLOT=$(echo "$SLOTS" | jq -r --arg p "${PATTERN:0:10}" \
            '.[] | select(.hostname | startswith($p)) | .hostname | split("-")[0]' | head -1)
          
          echo "slot=$SLOT" >> "$GITHUB_OUTPUT"

      - name: Remove CORS Rule
        if: steps.find-slot.outputs.slot != ''
        uses: jamesconsultingllc/manage-storage-cors-action@v1
        with:
          action: remove
          storage-account: ${{ vars.STORAGE_ACCOUNT_NAME }}
          storage-account-key: ${{ secrets.STORAGE_ACCOUNT_KEY }}
          origin: https://${{ steps.find-slot.outputs.slot }}-my-swa.azurestaticapps.net

      - name: Delete Preview Environment
        if: steps.find-slot.outputs.slot != ''
        run: |
          az staticwebapp environment delete \
            --name my-swa \
            --resource-group my-rg \
            --environment-name "${{ steps.find-slot.outputs.slot }}" \
            --yes
```

### Prune Stale Preview Origins

Removes every origin matching `origin-pattern` that isn't in `keep-origins`, in one update. Use it
with the hostnames of environments that still exist, so origins of deleted previews are cleaned up
even if a removal step was missed:

```yaml
- name: Prune CORS for deleted previews
  uses: jamesconsultingllc/manage-storage-cors-action@v1
  with:
    action: prune
    storage-account: mystorageaccount
    origin-pattern: https://myapp-*.azurestaticapps.net
    keep-origins: ${{ steps.envs.outputs.origins }}
```

`origin-pattern` defines the scope you allow prune to manage: every matching origin that isn't in
`keep-origins` is removed. It must start with a scheme and at least one host character (`https://*` is
rejected), but that alone doesn't make it safe: `https://h*` would also match `https://host.production.example`.
Use a pattern that only preview hosts can match (such as your app's `-<suffix>.azurestaticapps.net`
previews), and list any matching origins you want to keep, including production ones, in `keep-origins`.
Origins outside the pattern are never touched.

### Concurrency

Azure can't update CORS rules conditionally, and `add` (at the 5-rule limit), `remove` and `prune` rewrite
the whole rule set. The action re-reads the rules just before writing and fails if they changed since it
started, but two workflows can still race in the moment between that check and the write. Serialize every
job that manages CORS on the same storage account with a shared concurrency group that doesn't cancel
running jobs:

```yaml
concurrency:
  group: storage-cors-mystorageaccount
  cancel-in-progress: false
```

## Behavior Details

### Adding Rules

When you add a CORS rule:

1. **Check Existence** - If the origin is already in any rule (including rules with several origins), skip (idempotent)
2. **Count Rules** - Azure allows maximum 5 CORS rules per storage service
3. **Add or Consolidate**:
   - If < 5 rules: Add as a new rule
   - If = 5 rules: Add the origin to an existing rule with the same methods, headers and max age.
     If none matches, fail rather than change the permissions of other origins.

### Removing Rules

When you remove a CORS rule:

1. **Check Existence** - If origin doesn't exist, skip (idempotent)
2. **Clear All Rules** - Azure doesn't support partial deletion
3. **Re-add Remaining** - Re-add every other rule with its original settings, removing the origin from
   rules that list several origins
4. **Restore on Failure** - If re-adding fails, the previous rules are restored and the step fails

### Azure CORS Rule Limit

Azure Blob Storage allows a maximum of **5 CORS rules** per service. This action automatically handles this limit:

- When adding a 6th origin, it joins an existing rule with identical settings
- Each rule can have multiple comma-separated origins
- Rules with different settings are never merged, so no origin gains methods or headers

### Graceful Degradation

If `storage-account-key` is not provided and the key can't be retrieved with an Azure login:
- Action logs a warning and exits successfully
- Returns `cors-updated=false`
- Useful for environments where storage isn't configured

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Storage key missing and not retrievable | Warning logged, action succeeds |
| Invalid origin or max-age | Error, exit code 1 |
| 5 rules and no rule with matching settings | Error, rules unchanged |
| Update fails after rules were cleared | Previous rules restored, exit code 1 |
| Origin already exists (add) | Skip, return `updated=false` |
| Origin doesn't exist (remove) | Skip, return `updated=false` |
| Invalid action | Error, exit code 1 |
| Azure CLI error | Error with Azure message, exit code 1 |

## Requirements

- GitHub Actions runner with `bash` and `jq` installed (included in ubuntu-latest)
- Azure Storage account access key, or an Azure login that can list it
- Azure CLI installed (included in ubuntu-latest)

## Security

- The key is masked in logs and passed to the Azure CLI through `AZURE_STORAGE_KEY`, not as a
  command-line argument.
- The default methods and `*` headers are broad. Pass only what your app needs, for example
  `methods: PUT OPTIONS` and specific `allowed-headers` for browser uploads.

## Related Actions

- [resolve-swa-environment-action](https://github.com/jamesconsultingllc/resolve-swa-environment-action) - Resolve environments from branch names
- [sync-swa-settings-action](https://github.com/jamesconsultingllc/sync-swa-settings-action) - Sync app settings between environments

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

- 🐛 [Report Issues](https://github.com/jamesconsultingllc/manage-storage-cors-action/issues)
- 💡 [Request Features](https://github.com/jamesconsultingllc/manage-storage-cors-action/issues/new)
- 📖 [Documentation](https://github.com/jamesconsultingllc/manage-storage-cors-action#readme)

## Why This Action?

Azure Static Web Apps with blob storage backends need CORS configured for each preview environment. Without this:

- Preview environments can't load images or files from storage
- Manual CORS management is tedious and error-prone
- Orphaned CORS rules accumulate when environments are deleted

This action automates CORS lifecycle management, keeping your storage account clean and your preview environments functional.
