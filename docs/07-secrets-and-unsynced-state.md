# 07 — Secrets and unsynced state

Status: scripts implemented; migration exercised on 2026-10-25.

Both repositories are public. Git contains only configuration that is safe to publish. Everything
else lives on the persistent volume and moves through explicit, documented operations.

## What lives where

| Path | Content | Handling |
| ---- | ------- | -------- |
| Tracked YAML | `configuration.yaml`, automations, scripts, scenes, dashboards | Built into the image from the configuration repository |
| `blueprints/` | Downloaded or manually added blueprints | PVC only; state bundle |
| `.storage/` | Integration credentials, entity registry, UI-managed dashboards, ZHA and HTTP config | PVC only; state bundle |
| `secrets.yaml` | Home Assistant `!secret` values (`ha_base_url` and `camera_rtsp_url` for camera snapshots and notifications) | PVC only; state bundle; never Git |
| `zigbee.db` | Zigbee network state | PVC only; state bundle |
| `home-assistant_v2.db*` | History and recorder database | PVC only; state bundle |
| `backups/` | Home Assistant backup archives | PVC only; pulled to the Mac |
| `media/`, `tts/`, `www/community/` | Local media (including `media/camera` motion clips), generated TTS, HACS assets | PVC only; state bundle |
| `home-assistant.log*`, `.cache/`, `deps/` | Logs and regenerable caches | Not backed up |
| Kubernetes Secrets | Cluster credentials, including `operator-oauth` | Manual `kubectl`; never Git |
| Dashboard configuration | Household JSON in the manual `dashboard-config` Secret | Manual `kubectl`; never Git; recreate after a rebuild |
| Dashboard GHCR pull credential | Optional `ghcr-pull` Secret when the dashboard package is private | Manual `kubectl`; never Git |
| Agent secrets | `agent-auth` caller-token hash map, `agent-llm` API key, optional `agent-home-assistant` long-lived token | Manual `kubectl`; never Git; recreate after a rebuild |

`secrets.yaml` contains `ha_base_url` (the Tailscale HTTPS base URL) for the camera motion
notification image link and `camera_rtsp_url` for fresh TCP snapshots. It was created manually on the
PVC and is included in state bundles; never commit it. `.storage` still contains integration
credentials and must be treated as secret.

## Manual Kubernetes Secrets

Flux does not manage Secrets in v1. Create them directly and record their purpose here.

### Tailscale operator OAuth

The Tailscale Kubernetes Operator needs a long-lived OAuth client. It is stored in the manual Secret
`operator-oauth` in the `tailscale` namespace:

| Key | Value |
| --- | ----- |
| `client_id` | Tailscale OAuth client ID |
| `client_secret` | Tailscale OAuth client secret |

The OAuth client is tagged `tag:k8s-operator` and has **Services**, **Devices → Core**, and
**Auth Keys** read/write. The Secret is not managed by Flux and is not part of the Home Assistant
state bundle. After a cluster rebuild, recreate it before Flux installs the operator.

Rotation:

1. Create a new OAuth client with the same scopes and tag.
2. Replace the Secret:

   ```bash
   kubectl -n tailscale create secret generic operator-oauth \
     --from-literal=client_id='<new-id>' \
     --from-literal=client_secret='<new-secret>' \
     --dry-run=client -o yaml | kubectl apply -f -
   ```

3. Restart the operator pod:
   `kubectl -n tailscale delete pod -l app.kubernetes.io/name=tailscale-operator`
4. Verify `https://home-assistant.<tailnet>.ts.net/` still returns `200`.
5. Revoke the old OAuth client in the Tailscale admin console.

### Home Assistant secrets

```bash
kubectl create namespace home-assistant --dry-run=client -o yaml | kubectl apply -f -
kubectl -n home-assistant create secret generic home-assistant-secrets \
  --from-file=secrets.yaml=/path/to/home-assistant/secrets.yaml
```

If Home Assistant consumes `secrets.yaml` from disk, mount the Secret as a file rather than copying
it into the image:

```yaml
volumeMounts:
  - name: ha-secrets
    mountPath: /config/secrets.yaml
    subPath: secrets.yaml
    readOnly: true
volumes:
  - name: ha-secrets
    secret:
      secretName: home-assistant-secrets
```

Alternatively, keep `secrets.yaml` on the PVC via the state bundle. Do not do both with different
contents; pick one and document it.

### Dashboard configuration

The dashboard frontend reads `/config.json`, which contains the household location, bus stops, line
filters, and display choices. Because the repository is public, those values are not committed. The
real file lives in the manual Secret `dashboard-config` in the `dashboard` namespace:

| Key | Value |
| --- | ----- |
| `config.json` | The validated dashboard JSON |

Create or update it with:

```bash
python3 apps/dashboard/validate-config.py ~/dashboard-config.json
./scripts/create-dashboard-config-secret.sh ~/dashboard-config.json
kubectl -n dashboard delete pod -l app.kubernetes.io/name=dashboard
```

The frontend init container validates the mounted file and refuses to start if it is missing or
invalid. The dashboard's application loader would otherwise silently fall back to built-in defaults.
Keep the private JSON in the operator's password manager or encrypted backup inventory; it is not
part of the Home Assistant state bundle.

### Dashboard GHCR pull credential (optional)

The dashboard image (`ghcr.io/sousa99/home-sweet-home-dashboard:0.2.0`) was made public on
2026-10-26, so no pull Secret is required. If it must become private later, create a `read:packages`
token and a pull Secret:

```bash
kubectl -n dashboard create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<github-user> \
  --docker-password=<read-packages-token>
```

Then add `imagePullSecrets: [{name: ghcr-pull}]` to the frontend pod template in
`apps/dashboard/frontend.yaml`. Never commit the token. If the package is made public, do not add the
reference.

### Agent secrets

The agent uses three manual Secrets in the `agent` namespace. The full procedure, probe checks, and
recovery steps are in [14-agent.md](14-agent.md).

| Secret | Key | Required | Purpose |
| ------ | --- | -------- | ------- |
| `agent-auth` | `AGENT_AUTH_TOKENS` | Yes | Single-line JSON map of caller-token SHA-256 hashes |
| `agent-llm` | `LLM_API_KEY` | Yes | Remote OpenAI-compatible endpoint key |
| `agent-home-assistant` | `HOME_ASSISTANT_MCP_TOKEN` | No | Home Assistant long-lived access token |

Generate the caller-token hash map in `home-sweet-home-agent`; only the hash map goes into the
cluster and the plaintext bearer token is delivered to the caller separately. The Deployment expects
a single-line JSON object in `AGENT_AUTH_TOKENS`, so compact the generated file before creating the
Secret:

```bash
cd ~/Desktop/code/home-sweet-home/home-sweet-home-agent
pnpm token:generate -- --caller-id <caller> --permissions read,write,destructive --out tokens.json
python3 -c 'import json; print(json.dumps(json.load(open("tokens.json")), separators=(",", ":")))' \
  > tokens.inline.json

kubectl -n agent create secret generic agent-auth \
  --from-file=AGENT_AUTH_TOKENS=tokens.inline.json \
  --dry-run=client -o yaml | kubectl apply -f -
rm tokens.inline.json
kubectl -n agent create secret generic agent-llm \
  --from-literal=LLM_API_KEY='<llm-api-key>' \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n agent create secret generic agent-home-assistant \
  --from-literal=HOME_ASSISTANT_MCP_TOKEN='<long-lived-access-token>' \
  --dry-run=client -o yaml | kubectl apply -f -
```

The agent image is public in GHCR, so no pull Secret is required. If the package becomes private,
follow the same pull-secret pattern as the dashboard and document it here.

Rules:

- Never commit a Secret manifest with plaintext data, even briefly.
- Never commit a `kubectl` command that embeds a credential value.
- Record the Secret name, namespace, purpose, and rotation owner in this document.
- After a cluster rebuild, recreate manual Secrets before expecting the workload to work.
- Drift is expected because Flux cannot reconcile them. Audit at each recovery drill.

## State bundle

The bundle is the supported way to move private state between the Mac and the cluster. It is a
`tar.gz` archive plus a checksum.

### Default contents

- `.storage/`
- `secrets.yaml` (if present)
- `zigbee.db`
- `blueprints/`
- `backups/`
- `home-assistant_v2.db`, `home-assistant_v2.db-wal`, `home-assistant_v2.db-shm`
- `media/` (including `media/camera` motion recordings)
- `tts/`
- `www/community/`

Excluded: tracked YAML, logs, `.cache/`, `deps/`, and anything already in the image. Use
`--no-database` or `--no-media` when a smaller bundle is acceptable.

### Create

Stop Home Assistant before creating a bundle so `.storage` and SQLite are consistent:

```bash
cd ~/Desktop/code/home-sweet-home/home-sweet-home-home-assistant
docker compose stop home-assistant
```

Run from the `home-sweet-lab` repository root:

```bash
cd ~/Desktop/code/home-sweet-lab
./scripts/create-state-bundle.sh
```

The script defaults to `../home-sweet-home/home-sweet-home-home-assistant/config` and writes a
timestamped archive plus `.sha256` into `bundles/`. It uses `config/backups` when that directory has
files; otherwise it uses the sibling repository `backups/` directory, which is the Compose host
mount. `--backups-dir` overrides the choice. The created and checksum files are ignored by Git.

Use `--config-dir` for a different configuration, `--no-database` to omit recorder history, or
`--no-media` to omit media, TTS, and HACS assets. The checksum file contains the hash in its first
field; the restore step compares that value before extracting.

The Mac deployment is retired after migration. Do not start it again while the cluster owns the
ZBT-2.

### Upload

Run from the repository root:

```bash
./scripts/upload-state-bundle.sh bundles/home-assistant-state-<timestamp>.tar.gz
```

The script creates a temporary `ha-upload` pod that mounts the PVC, uploads the archive and checksum
into `/config/import/` in chunks with retries, verifies the remote SHA-256, and deletes the pod. Use
`--retries` or `HASS_UPLOAD_CHUNK_SIZE` to tune the transfer. The helper pod also triggers
`local-path` provisioning when the PVC is still `Pending`.

Restart Home Assistant so the restore init container runs. Because Flux manages the Deployment, do
not use `kubectl rollout restart`; delete the pod and let the ReplicaSet recreate it:

```bash
kubectl -n home-assistant delete pod -l app.kubernetes.io/name=home-assistant
kubectl -n home-assistant rollout status deployment/home-assistant --timeout=10m
kubectl -n home-assistant logs deploy/home-assistant -c restore-state
kubectl -n home-assistant logs deploy/home-assistant -c configure-http
```

For the first migration, commit the Deployment with `replicas: 0`, upload the bundle, then commit
`replicas: 1`. That avoids starting Home Assistant against an empty volume.

### Restore behavior

- The script verifies the checksum before touching `/config`.
- It rejects absolute paths and `..` path traversal.
- A mismatch or extraction failure exits non-zero and leaves the archive in `/config/import/` for
  inspection.
- After extraction, the image patches ZHA to `/dev/zbt2` with hardware flow control and 460800 baud.
- Applied archives move to `/config/import/applied/` and are not re-applied on the next restart.
- To apply a new bundle, upload it with a new filename. To re-apply the same content, upload it
  under a new name or remove its marker from `applied/` deliberately.
- Keep at least the previous bundle until the new state has been verified.
- The 2026-10-25 migration applied
  `home-assistant-state-20261025-083605.tar.gz`; it remains under `import/applied/`.

The `configure-http` init container separately enforces the reverse-proxy settings in
`.storage/http`. See [06-home-assistant.md](06-home-assistant.md).

### Never commit

`*.tar`, `*.tar.gz`, `*.tgz`, `*.zip`, `bundles/`, `backups/`, and `secrets/` are ignored. Do not
override those rules. A bundle contains credentials, device keys, and household history.

## Manual edits are temporary

The image seed overwrites tracked YAML at every start. If a tracked file is edited on the server, the
edit disappears at the next pod restart. Make the change in the configuration repository instead.

Untracked files on the PVC are not overwritten by the seed and are safe to edit manually, but they
are also not backed up unless they are part of a bundle or a Home Assistant backup.

To pull UI-created YAML changes back into the checkout for review and commit, use
[`scripts/pull-config.sh`](../scripts/pull-config.sh); see
[10-ui-to-git.md](10-ui-to-git.md).

## Rotation checklist

1. Rotate the credential at the source.
2. Update the manual Secret or the state file on the PVC.
3. Restart the workload.
4. Verify the integration or service.
5. Revoke the old credential.
6. Record the date and owner in this document.
