# Weekly work report:
## Tekton Pipelines Install
### Installing Tekton Pipelines on Kubernetes
To install Tekton Pipelines on a Kubernetes cluster:
1. Run the following command to install Tekton Pipelines and its dependencies:
```shell=
$ kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
```
Or, for the nightly release, use:
```shell=
$ kubectl apply --filename https://storage.googleapis.com/tekton-releases-nightly/pipeline/latest/release.yaml
```
You can install a specific release using previous/$VERSION_NUMBER. For example:
```shell=
$ kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/previous/v0.2.0/release.yaml
```
If your container runtime does not support image-reference:tag@digest (for example, like cri-o used in OpenShift 4.x), use release.notags.yaml instead:
```shell=
$ kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/latest/release.notags.yaml
```
2. Monitor the installation using the following command until all components show a Running status:
```shell=
$ kubectl get pods --namespace tekton-pipelines --watch
```
![](https://i.imgur.com/9W3DAd4.png)

## Network Latency Environment Simulation
### Multiple Kubernetes Cluster
![](https://i.imgur.com/89TOwKN.png)
### Single Kubernetes Cluster
![](https://i.imgur.com/wZYqgCq.png)

# Reference
* [knative](https://knative.dev/docs/)
* [Tekton Pipelines](https://github.com/tektoncd/pipeline)