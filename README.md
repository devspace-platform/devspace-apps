# devspace.site-gateway

An External-Apps repository for [Cozystack](https://cozystack.io), built around
the `PackageSource` model.

## Layout

```text
packages/
  core/platform/sources/site-gateway.yaml   # PackageSource: variants, components, dependsOn
  apps/site-gateway/                        # application Helm chart
  system/site-gateway-rd/                   # ApplicationDefinition registration (cozyrds/)
```

## Publish

```bash
cozypkg validate .
cozypkg push oci://<registry>/site-gateway:<tag>
```

## Connect and install (on a Cozystack cluster)

```bash
cozypkg tap oci://<registry>/site-gateway:<tag>   # connect the repository; installs nothing
cozypkg add devspace.site-gateway                          # install the app
```
