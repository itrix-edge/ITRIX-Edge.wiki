# Weekly work report:
## Knative on On-Premise Kubernetes Cluster
### Last week issues
* Demo service
![](https://i.imgur.com/0f0yWJI.png)
* CoreDns could not resolve the hostname of example.com
![](https://i.imgur.com/A2vgY5z.png)

### Solution
#### Preparation
If you’re using kube-proxy in IPVS mode, since Kubernetes v1.14.2 you have to enable strict ARP mode.

Note, you don’t need this if you’re using kube-router as service-proxy because it is enabling strict arp by default.

You can achieve this by editing kube-proxy config in current cluster:
```shell=
$ kubectl edit configmap -n kube-system kube-proxy
```
and set:
```yaml=
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "ipvs"
ipvs:
  strictARP: true
```
#### Installation By Manifest
To install MetalLB, apply the manifest:
```shell=
$ kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.3/manifests/namespace.yaml
$ kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.3/manifests/metallb.yaml
# On first install only
$ kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"
```

#### Set Metalb config
```shell=
$ vim metalb-config.yaml
$ kubectl apply -f metalb-config.yaml

-----------------------------------------------------
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 10.172.21.120-10.172.21.125
```
###  Demo Knative on On-Premise Kubernetes Cluster
* Demo service
![](https://i.imgur.com/gX8EwFE.png)
* Service domain change to xip.ip
![](https://i.imgur.com/Vhe8Khx.png)

### Knative component
* Serving component
* Eventing component
* Building component (deprecated) --->  [Tekton Pipelines](https://github.com/tektoncd/pipeline)
![](https://i.imgur.com/dIxSxkk.png)

# Reference
* [oam-kubernetes-runtime](https://github.com/crossplane/oam-kubernetes-runtime)
* [knative](https://knative.dev/docs/)
