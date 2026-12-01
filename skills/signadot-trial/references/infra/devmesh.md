# DevMesh (default)

## What it shows

Signadot's own request routing, with no service mesh: a sidecar (`sd-sidecar`) in the called service's pod sends
requests with a sandbox's key to that sandbox. How it works: the DevMesh guide (Docs).

## Install before HotROD

Nothing.

## Overlay and operator values

- HotROD overlay: `devmesh` (its workloads carry `sidecar.signadot.com/inject: "true"`).
- `install-operator.sh` flags: none (`--proxy sd-sidecar` is the default).

## Mesh check

`install-operator.sh` prints `sidecars: 4/4`: driver, frontend, location and route each run an `sd-sidecar`
container. To see it yourself:

```bash
"$T/bin/kc" -n hotrod get pods -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.spec.containers[*].name}{"\n"}{end}'
```

The basics then prove routing on DevMesh.

## Tear down

Removed with the operator (see teardown.md); nothing extra.

## Docs

- https://www.signadot.com/docs/guides/request-routing/devmesh.md (how DevMesh routes requests)
