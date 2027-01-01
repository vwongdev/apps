# BookOrbit
Manifests for [BookOrbit](https://github.com/bookorbit/bookorbit), deployed on k3s only.

## Access
- **Browser**: `https://books.vwong.dev`, behind Cloudflare Access
- **Mobile and reader apps**: `http://<node>:30300` over the tailnet, since they cannot complete the Access login

The tailnet policy must allow the port:
```json
{"src": ["autogroup:admin"], "dst": ["tag:k3s"], "ip": ["tcp:30300"]}
```

## Setup
The setup page asks for a token, generated in the cluster:
```sh
kubectl get secret bookorbit -n bookorbit -o jsonpath='{.data.SETUP_BOOTSTRAP_TOKEN}' | base64 -d
```

Create a library from a folder under `/books`.

## Storage
The `books` and `data` volumes and the `bookorbit-db` database hold the library. Removing the app from this repository deletes them.

## Backups
[K8up](https://k8up.io) backs up both volumes and a dump of the database to Cloudflare R2 each day, keeping 7 daily, 4 weekly and 6 monthly backups. List them with:
```sh
kubectl get snapshots -n bookorbit
```
