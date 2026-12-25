# Site-to-site IPsec gateway

Connects a tenant to a customer network over IPsec. In the dashboard it is the SiteGateway application under NaaS. The application gets a public IP right away, through a WholeIP service on cozy-proxy. Once `peer` is set, a VM boots from a disk cloned from the ubuntu-24.04 image in cozy-public, and strongSwan on it holds the tunnel. Billing counts the public IP, the CPU and memory of the VM and its disk, the same as for a regular VM.

The customer network sees the tenant at a single address, `localAddress`, where `exposedServices` are open to it. Tenant pods reach hosts behind the customer device through a `site-gateway-<app>-<name>` Service, one per `remoteTargets` entry. The VM pulls the tunnel and forwarding config from the application secret every 30 seconds, so these edits in the dashboard apply without restarting the VM. On the same schedule it starts the tunnel again if it is down. There is no ssh on the VM.

`system/site-gateway-rd` installs the ApplicationDefinition and gives tenant admins access to SiteGateway. `apps/site-gateway` is the chart every SiteGateway in a tenant is installed from. After editing `values.yaml`, run `make generate` to rebuild the schema and refresh the RD, including the icon from `logos/site-gateway.svg`.

## Customer device setup

Create the application without `peer` first. It gets a public IP in its services and a pre-shared key in its secrets. Set up the customer device with them:

- IKEv2 with a pre-shared key, the local ID is the device address and the remote ID is the gateway public IP
- proposals from `peer.ike` and `peer.esp`
- traffic selectors from `peer.subnets` to `localAddress/32`
- NAT traversal on, the gateway is behind NAT

Then set `peer.address` and `peer.subnets` in the application, and the gateway brings the tunnel up.

## Cluster requirements

- packages cozy-proxy, kubevirt, kubevirt-cdi and vm-default-images, with `vm-default-images-ubuntu-24.04` in cozy-public
- storage class `replicated`
- `api` in `publishing.exposedServices`, the VM reads its config at the published API endpoint

## Checks

```bash
make -C packages/apps/site-gateway test
cozypkg validate . --helm-lint
```

On a cluster, after `cozypkg add devspace.site-gateway`:

```bash
kubectl get packagesource,package devspace.site-gateway
kubectl get applicationdefinition site-gateway
kubectl -n cozy-system get externalartifact devspace-site-gateway-default-site-gateway
```

In a test tenant, create a SiteGateway without `peer`. The `site-gateway-<app>` service gets a public IP and the `site-gateway-<app>` secret gets a `psk` key. With `peer` set, the customer network reaches `localAddress` on the `listenPort` of each `exposedServices` entry.
