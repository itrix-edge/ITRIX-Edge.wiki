# Weekly work report:
## Network Latency Environment Simulation
### Multiple Kubernetes Cluster
![](https://i.imgur.com/psVbBRt.png)
### User Connect Kubernetes Cluster Simulation
![](https://i.imgur.com/kPdKqtd.png)

## Tekton Pipline Demo 1 Hello
### Create Task
What better place to start than with a good ‘ole “Hello World” example? For this example, you’ll start with the most basic building block of a pipeline: a task. This task will simply start up a container, write “Hello World”, and end:
```yaml=
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: echo-hello-world
spec:
  steps:
    - name: echo
      image: ubuntu
      command:
        - echo
      args:
        - "Hello World"
```
### Create TaskRun
```yaml=
apiVersion: tekton.dev/v1beta1
kind: TaskRun
metadata:
  name: echo-hello-world-task-run
spec:
  taskRef:
    name: echo-hello-world
```
###  Check out Tekton’s description of your TaskRun
```shell=
$ tkn taskrun describe echo-hello-world-task-run
$ tkn taskrun logs echo-hello-world-task-run
```
![](https://i.imgur.com/nIBjhO7.png)

## Token Pipeline Demo 2 Building a Container
### Create build docker image task
```yaml=
apiVersion: tekton.dev/v1beta1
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
### Create Task Run
```shell=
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
### Check the status of the TaskRun using the Tekton CLI
```shell=
$ tkn taskrun describe build-docker-image-from-git-source-task-run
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

STARTED        DURATION     STATUS
1 minute ago   39 seconds   Failed

Message

"step-build-and-push" exited with code 1 (image: "docker-pullable://gcr.io/kaniko-project/executor@sha256:565d31516f9bb91763dcf8e23ee161144fd4e27624b257674136c71559ce4493"); for logs run: kubectl -n default logs build-docker-image-from-git-source-task-run-pod-p6xqg -c step-build-and-push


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
 ∙ create-dir-builtimage-pf6sk      Completed
 ∙ git-source-docker-source-96pst   Completed
 ∙ build-and-push                   Error
 ∙ image-digest-exporter-9rgfr      Error

🚗 Sidecars

No sidecars
```

# Reference
* [knative](https://knative.dev/docs/)
* [Tekton Pipelines](https://github.com/tektoncd/pipeline)
