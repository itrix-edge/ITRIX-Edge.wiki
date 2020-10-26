# Weekly work report:
## Network Latency Environment Simulation
### CDC Kubernetes Cluster
![](https://i.imgur.com/1SqKl5O.png)
### Kubernetes Cluster 1 Status (10.172.21.100)
![](https://i.imgur.com/JSbmAUQ.png)
### Kubernetes Cluster 2 Status (10.172.21.102)
![](https://i.imgur.com/VWhl8Uo.png)
### UE1 Connect Kubernetes Cluster 1 (10 ms)
![](https://i.imgur.com/ZZZmMVf.png)
### UE1 Connect Kubernetes Cluster 2 (100 ms)
![](https://i.imgur.com/jdThGkb.png)
### UE2 Connect Kubernetes Cluster 1 (100 ms)
![](https://i.imgur.com/ydfP2p2.png)
### UE2 Connect Kubernetes Cluster 2 (10 ms)
![](https://i.imgur.com/PWqXQP5.png)

## Token Pipeline
### Creating and running a Pipeline
A Pipeline defines an ordered series of Tasks that you want to execute along with the corresponding inputs and outputs for each Task. You can specify whether the output of one Task is used as an input for the next Task using the from property. Pipelines offer the same variable substitution as Tasks.

Below is an example definition of a Pipeline:
```yaml=
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata:
  name: tutorial-pipeline
spec:
  resources:
    - name: source-repo
      type: git
    - name: web-image
      type: image
  tasks:
    - name: build-skaffold-web
      taskRef:
        name: build-docker-image-from-git-source
      params:
        - name: pathToDockerFile
          value: Dockerfile
        - name: pathToContext
          value: /workspace/docker-source/examples/microservices/leeroy-web #configure: may change according to your source
      resources:
        inputs:
          - name: docker-source
            resource: source-repo
        outputs:
          - name: builtImage
            resource: web-image
    - name: deploy-web
      taskRef:
        name: deploy-using-kubectl
      resources:
        inputs:
          - name: source
            resource: source-repo
          - name: image
            resource: web-image
            from:
              - build-skaffold-web
      params:
        - name: path
          value: /workspace/source/examples/microservices/leeroy-web/kubernetes/deployment.yaml #configure: may change according to your source
        - name: yamlPathToImage
          value: "spec.template.spec.containers[0].image"
```
The above Pipeline is referencing a Task called deploy-using-kubectl defined as follows:
```yaml=
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: deploy-using-kubectl
spec:
  params:
    - name: path
      type: string
      description: Path to the manifest to apply
    - name: yamlPathToImage
      type: string
      description: |
        The path to the image to replace in the yaml manifest (arg to yq)
  resources:
    inputs:
      - name: source
        type: git
      - name: image
        type: image
  steps:
    - name: replace-image
      image: mikefarah/yq
      command: ["yq"]
      args:
        - "w"
        - "-i"
        - "$(params.path)"
        - "$(params.yamlPathToImage)"
        - "$(resources.inputs.image.url)"
    - name: run-kubectl
      image: lachlanevenson/k8s-kubectl
      command: ["kubectl"]
      args:
        - "apply"
        - "-f"
        - "$(params.path)"
```
### Configuring Pipeline execution credentials
The run-kubectl step in the above example requires additional permissions. You must grant those permissions to your ServiceAccount.
First, create a new role called tutorial-role:
```shell=
kubectl create clusterrole tutorial-role \
               --verb=* \
               --resource=deployments,deployments.apps
```
Next, assign this new role to your ServiceAccount:
```shell=
kubectl create clusterrolebinding tutorial-binding \
             --clusterrole=tutorial-role \
             --serviceaccount=default:tutorial-service
```
To run your Pipeline, instantiate it with a PipelineRun as follows:
```yaml=
apiVersion: tekton.dev/v1beta1
kind: PipelineRun
metadata:
  name: tutorial-pipeline-run-1
spec:
  serviceAccountName: tutorial-service
  pipelineRef:
    name: tutorial-pipeline
  resources:
    - name: source-repo
      resourceRef:
        name: skaffold-git
    - name: web-image
      resourceRef:
        name: skaffold-image-leeroy-web
```
![](https://i.imgur.com/OOPOqOr.png)

# Reference
* [knative](https://knative.dev/docs/)
* [Tekton Pipelines](https://github.com/tektoncd/pipeline)