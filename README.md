# DevSpace packages for Cozystack

Maintained by [Cloupard](https://cloupard.kz/), a [Cozystack adopter](https://github.com/cozystack/cozystack/blob/main/ADOPTERS.md).

An External-Apps repository for [Cozystack](https://cozystack.io):
DevSpace applications packaged for the Cozystack Marketplace,
built around the `PackageSource` model.

## Applications

| PackageSource | Description |
| --- | --- |
| `devspace.site-gateway` | S2S IPsec gateway |
| `devspace.kubernetes-cluster` | Kubernetes control plane and worker pool in one form |

## Requirements

`devspace.site-gateway`: installing this application also pulls in the platform
KubeVirt stack and the `vm-default-images` package (16 VM images). Make sure
cluster storage has headroom for the images and for each gateway VM disk.

`devspace.kubernetes-cluster`: installing this application also pulls in the
platform Kubernetes packages and `kubernetes-worker-image`, which keeps the Talos
image for worker nodes on the `replicated` storage class.

## Layout

```text
packages/
  core/platform/sources/   # one PackageSource per application
  apps/<app>/              # application Helm charts
  system/<app>-rd/         # ApplicationDefinition registration (cozyrds/)
```

## Publish

Releases are built, pushed and keyless-signed by CI on `v*` tags.
Artifacts live in `oci://harbor.devspace.cloupard.io/devspace-apps/packages`.

Local validation:

```bash
cozypkg validate . --helm-lint
```

## Connect and install (on a Cozystack cluster)

```bash
cozypkg tap oci://harbor.devspace.cloupard.io/devspace-apps/packages:<tag>   # connect; installs nothing
cozypkg add devspace.site-gateway                                            # install the app
cozypkg add devspace.kubernetes-cluster
```