# Orca

Argo CD discovers this directory through the homelab apps ApplicationSet. Sync the `orca` application to run `ghcr.io/jdamp/orca:latest`. Both clients need access to `orca.mauzlab.de` on the homelab network. Point that hostname at the Traefik load balancer. The route uses Traefik’s existing `*.mauzlab.de` certificate. [Orca image and build workflow](https://github.com/jdamp/orca)

The single replica uses two `local-path` volumes. `orca-home` (5 GiB) stores Orca state, paired devices, and agent credentials under `/home/node`. `orca-workspace` (20 GiB) stores repositories and project files under `/home/node/projects`. Both claims must be on the same node.

## Connect and sign in

Open the HTTPS link printed by the first command in a browser. For Orca Mobile, scan the QR code or paste the link from the second command into the app’s **Pair** screen. Keep pairing links private.

```sh
kubectl -n orca exec deployment/orca -- sh -c 'orca-ide pair --address "$ORCA_PAIRING_ADDRESS"'
kubectl -n orca exec -it deployment/orca -- sh -c 'orca-ide pair --mobile --address "$ORCA_PAIRING_ADDRESS"'
```

Clone or create repositories under `/home/node/projects` and add them from the paired client, or register one from the pod with `orca-ide repo add --path /home/node/projects/<repo>`. Sign in from a terminal on the server with `codex login --device-auth`, `claude auth login`, or `pi` followed by `/login`.

To pull a new `latest` build, restart the deployment with `kubectl -n orca rollout restart deployment/orca`. To pin a build, set the image tag or digest in [deployment.yaml](deployment.yaml) and sync the change in Argo CD. Replacing the pod ends active processes. The volumes retain saved data and the server identity.

Orca’s embedded worktree browser and Codex’s Linux sandbox need a container runtime profile that permits unprivileged user namespaces. The Orca web client can connect with the supplied pod security settings.
