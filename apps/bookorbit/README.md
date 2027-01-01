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
The `books` and `data` volumes and the `bookorbit-db` database hold the only copy of the library. Removing the app from this repository deletes them.
