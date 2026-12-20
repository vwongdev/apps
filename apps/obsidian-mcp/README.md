# Obsidian MCP
Manifests for [obsidian-mcp](https://github.com/VWongDev/obsidian-mcp).

## Secrets
[`base/secrets.yaml`](base/secrets.yaml) syncs the `obsidian-mcp-sync` JSON secret from AWS Secrets Manager or GCP Secret Manager. Each key becomes an environment variable.

| Key | Value |
|---|---|
| `OBSIDIAN_AUTH_TOKEN` | Obsidian [account token](https://github.com/VWongDev/obsidian-mcp#sync-client) |
| `VAULT_PASSWORD` | Encryption password, if any |

[`base/kustomization.yaml`](base/kustomization.yaml) sets `ISSUER_URL`, `ALLOWED_SUBJECTS` and `VAULT_NAME`. Overlays set `PUBLIC_URL` and `AUDIENCE`.

On k3s, Cloudflare Access authenticates users before requests reach the cluster, so the overlay switches the server to Access's assertion. [`overlays/k3s-prod/access.yaml`](overlays/k3s-prod/access.yaml) syncs `ISSUER_URL` and `AUDIENCE` from the `cloudflare-access` key kube publishes, and `ALLOWED_EMAILS` from the `obsidian-mcp-access` key, such as `{"ALLOWED_EMAILS": "user@example.com"}`.

```sh
aws secretsmanager create-secret --name obsidian-mcp-sync --secret-string file://sync.json
gcloud secrets create obsidian-mcp-sync --data-file sync.json
```

On k3d and k3s, add the key to kube's secret store, starting from its [k3d](https://github.com/VWongDev/kube/blob/main/providers/k3d/secret-store.example.yaml) or [k3s](https://github.com/VWongDev/kube/blob/main/providers/k3s/secret-store.example.yaml) example.
