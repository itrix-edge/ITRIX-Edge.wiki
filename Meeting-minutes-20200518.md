Weekly work report:

Kubeflow  
1. Minimum system requirements 

The Kubernetes cluster must meet the following minimum requirements:
* Your cluster must include at least one worker node with a minimum of:
  * 4 CPU
  * 50 GB storage
  * 12 GB memory
* The recommended Kubernetes version is 1.14. Kubeflow has been validated and tested on Kubernetes 1.14.
  * Your cluster must run at least Kubernetes version 1.11.
  * Kubeflow does not work on Kubernetes 1.16.
  * Older versions of Kubernetes may not be compatible with the latest Kubeflow versions. The following matrix provides information about compatibility between Kubeflow and Kubernetes versions.
![](https://i.imgur.com/rhYUKgU.png)

2. Kubeflow on kubernetes
  * ksonnet install kubeflow
  * kubeflow official yaml deployed install

Relate Issues:
[Kubeflow on arm64](https://github.com/kubeflow/kubeflow/issues/2337)

