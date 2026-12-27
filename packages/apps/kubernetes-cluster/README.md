# Kubernetes cluster

A managed Kubernetes cluster from one form. In the dashboard it is the KubernetesCluster application under IaaS. It creates two releases from the platform charts, `kubernetes-<name>` for the control plane and addons and `kubernetes-nodes-<name>-md0` for the worker pool. The charts are not forked, this one only passes values to them.

The kubeconfig is in the application secrets, in `kubernetes-<name>-admin-kubeconfig`. One more pool can be added to the cluster with the built-in Kubernetes Nodes application, `cluster` set to `<name>`. Remove such pools before the cluster itself.

The name must not match an existing Kubernetes application in the tenant, the release fails with a message in this case.

## Values

The form shows only the fields described in `values.yaml` with `@param` and `@field`. The rest of `values.yaml` holds the defaults of the platform charts for Cozystack v1.7.4, without the Proxmox sections. All of them can be set in the application spec by hand:

```yaml
apiVersion: apps.cozystack.io/v1alpha1
kind: KubernetesCluster
metadata:
  name: demo
  namespace: tenant-example
spec:
  controlPlane:
    apiServer:
      resourcesPreset: c1.large
  nodes:
    maxUnhealthy: "30%"
```

`nodes` goes to the pool, `version` and `talos` go to both releases, everything else goes to the cluster. A key missing in `values.yaml` is passed as is, so a new field of a platform chart works before it gets a default here.

Two defaults differ from the platform charts:

- `nodes.roles` is `[ingress-nginx]`, so the ingress addon has nodes to run on
- `nodes.osImage.builtin` clones the node disk from the Talos image in cozy-public. To download the image over HTTP set `nodes.osImage.factory`, an empty `{}` takes the address from `talos.imageFactoryURL`

Changing `version` updates the control plane first and the nodes after it.

After editing `values.yaml`, run `make generate` with cozyvalues-gen v1.7.0 or newer to rebuild the schema and refresh the RD, including the icon and the order of the form fields. Older versions drop the limit on the cluster name.

## Cluster requirements

- packages kubernetes-application, kubernetes-nodes-application and kubernetes-worker-image
- Talos image from `talos.version` and `talos.schematicID` in cozy-public, on storage class `replicated`
- etcd available to the tenant

## Checks

```bash
make -C packages/apps/kubernetes-cluster test
cozypkg validate . --helm-lint
```

On a cluster, after `cozypkg add devspace.kubernetes-cluster`:

```bash
kubectl get packagesource,package devspace.kubernetes-cluster
kubectl get applicationdefinition kubernetes-cluster
kubectl -n cozy-system get externalartifact devspace-kubernetes-cluster-default-kubernetes-cluster
```
