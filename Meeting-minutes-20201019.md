# Weekly work report:
## Token Pipeline Demo - Building a Container
* PipelineResource: which defines an input into, or an output from, a Task.
* Task: A content.
* Taskrun: Definitions could fill in any parameters required by a task.
### Create secret for your container registry
```yaml=
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dockerhub-service
secrets:
  - name: dockercreds
```
### Define one input for the code that will be built (input)
```yaml=
apiVersion: tekton.dev/v1alpha1
kind: PipelineResource
metadata:
  name: sinatra-hello-world-git
spec:
  type: git
  params:
    - name: revision
      value: main
    - name: url
      value: https://github.com/BrianMMcClain/sinatra-hello-world
```
### Define where to publish the container image (output)
```yaml=
apiVersion: tekton.dev/v1alpha1
kind: PipelineResource
metadata:
  name: sinatra-hello-world-tekton-demo-image
spec:
  type: image
  params:
    - name: url
      value: <Docker-Hub>/sinatra-hello-world-tekton-demo
```

### Create the Task that will build the container
```yaml=
piVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: build-docker-image-from-git-source
spec:
  params:
    - name: pathToDockerFile
      type: string
      description: The path to the dockerfile to build
      default: $(resources.inputs.docker-source.path)/Dockerfile
    - name: pathToContext
      type: string
      description: |
        The build context used by Kaniko
        (https://github.com/GoogleContainerTools/kaniko#kaniko-build-contexts)
      default: $(resources.inputs.docker-source.path)
  resources:
    inputs:
      - name: docker-source
        type: git
    outputs:
      - name: builtImage
        type: image
  steps:
    - name: build-and-push
      image: gcr.io/kaniko-project/executor:v0.17.1
      # specifying DOCKER_CONFIG is required to allow kaniko to detect docker credential
      env:
        - name: "DOCKER_CONFIG"
          value: "/tekton/home/.docker/"
      command:
        - /kaniko/executor
      args:
        - --dockerfile=$(params.pathToDockerFile)
        - --destination=$(resources.outputs.builtImage.url)
        - --context=$(params.pathToContext)
```
### TaskRunner to run the Task
```yaml=
apiVersion: tekton.dev/v1beta1
kind: TaskRun
metadata:
  name: build-docker-image-from-git-source-task-run
spec:
  serviceAccountName: dockerhub-service
  taskRef:
    name: build-docker-image-from-git-source
  params:
    - name: pathToDockerFile
      value: Dockerfile
  resources:
    inputs:
      - name: docker-source
        resourceRef:
          name: sinatra-hello-world-git
    outputs:
      - name: builtImage
        resourceRef:
          name: sinatra-hello-world-tekton-demo-image
```
```shell=
(base) root@k8s-master-r530:~/tekon-pipeline# tkn taskrun describe build-docker-image-from-git-source-task-run
Name:              build-docker-image-from-git-source-task-run
Namespace:         default
Task Ref:          build-docker-image-from-git-source
Service Account:   dockerhub-service
Timeout:           1h0m0s
Labels:
 app.kubernetes.io/managed-by=tekton-pipelines
 tekton.dev/task=build-docker-image-from-git-source

🌡️  Status

STARTED          DURATION    STATUS
14 seconds ago   ---         Running

📨 Input Resources

 NAME              RESOURCE REF
 ∙ docker-source   sinatra-hello-world-git

📡 Output Resources

 NAME           RESOURCE REF
 ∙ builtImage   sinatra-hello-world-tekton-demo-image

⚓ Params

 NAME                 VALUE
 ∙ pathToDockerFile   Dockerfile

📝 Results

 No results

📂 Workspaces

 No workspaces

🦶 Steps

 NAME                               STATUS
 ∙ create-dir-builtimage-vp4fz      Running
 ∙ git-source-docker-source-jnsb6   Running
 ∙ build-and-push                   Running
 ∙ image-digest-exporter-sgdmw      Running

🚗 Sidecars

No sidecars

```
## Network Latency Environment Simulation
### Multiple Kubernetes Cluster
![](https://i.imgur.com/bRatl5i.png)


# Reference
* [knative](https://knative.dev/docs/)
* [Tekton Pipelines](https://github.com/tektoncd/pipeline)