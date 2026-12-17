# DevSpace packages for Cozystack

An External-Apps repository for [Cozystack](https://cozystack.io):
DevSpace applications packaged for the Cozystack Marketplace,
built around the `PackageSource` model.

## Applications

| PackageSource | Description |
| --- | --- |
| `devspace.site-gateway` | S2S IPsec gateway |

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
```