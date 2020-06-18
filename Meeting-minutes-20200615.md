# Weekly work report:

## kubernetes Job
A Job creates one or more Pods and ensures that a specified number of them successfully terminate. As pods successfully complete, the Job tracks the successful completions. When a specified number of successful completions is reached, the task (ie, Job) is complete. Deleting a Job will clean up the Pods it created.
* controllers/job.yaml
```yaml=
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl
        command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```
* Describe Job
```shell=
$ kubectl describe jobs/pi

Name:           pi
Namespace:      default
Selector:       controller-uid=c9948307-e56d-4b5d-8302-ae2d7b7da67c
Labels:         controller-uid=c9948307-e56d-4b5d-8302-ae2d7b7da67c
                job-name=pi
Annotations:    kubectl.kubernetes.io/last-applied-configuration:
                  {"apiVersion":"batch/v1","kind":"Job","metadata":{"annotations":{},"name":"pi","namespace":"default"},"spec":{"backoffLimit":4,"template":...
Parallelism:    1
Completions:    1
Start Time:     Mon, 02 Dec 2019 15:20:11 +0200
Completed At:   Mon, 02 Dec 2019 15:21:16 +0200
Duration:       65s
Pods Statuses:  0 Running / 1 Succeeded / 0 Failed
Pod Template:
  Labels:  controller-uid=c9948307-e56d-4b5d-8302-ae2d7b7da67c
           job-name=pi
  Containers:
   pi:
    Image:      perl
    Port:       <none>
    Host Port:  <none>
    Command:
      perl
      -Mbignum=bpi
      -wle
      print bpi(2000)
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
Events:
  Type    Reason            Age   From            Message
  ----    ------            ----  ----            -------
  Normal  SuccessfulCreate  14m   job-controller  Created pod: pi-5rwd7
```

## Kubeflow pipeline
A pipeline with the following tasks:
  * Preprocess: This task prepares the training data.
  * Train: This task uses the preprocessed training data to train the model.
  * Predict: This task deploys the trained model as an ML service and gets predictions for the testing dataset.
  * Confusion matrix: This task uses the output of the prediction task to build a confusion matrix.
  * ROC: This task uses the output of the prediction task to perform ROC analysis.
![](https://i.imgur.com/r9oHXLD.png)

* Pipeline flow

![](https://i.imgur.com/LUXjceo.png)

* Pipeline flow yaml

![](https://i.imgur.com/kozzhp6.png)

* Run pipeline

![](https://i.imgur.com/1zygLI7.png)

* Run pipeline status

![](https://i.imgur.com/XLE5pNl.png)

* Run pipeline result

![](https://i.imgur.com/3cSLmma.png)

* Upload pipeline

![](https://i.imgur.com/v3pAz5l.png)

## HW / SW Status

### Hardware
Retrieve additional HW parts for TX2 modules. Those HW parts can integrate one TX2 appliance into a single box.
We'll create one box for our demo case.

### Software

#### Demo case scenario
TBD


## Reference:
* [kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)