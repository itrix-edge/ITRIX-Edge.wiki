Weekly work report:

Kubeflow  
1. Kubeflow on kubernetes 
* Install on central cloud
The Kubernetes cluster must meet the following minimum requirements:
* Your cluster must include at least one worker node with a minimum of:
  * 4 CPU (core)
  * 50 GB storage
  * 12 GB memory
* The recommended Kubernetes version is 1.14. Kubeflow has been validated and tested on Kubernetes 1.14.
  * Your cluster must run at least Kubernetes version 1.11.
  * Kubeflow does not work on Kubernetes 1.16.
  * Older versions of Kubernetes may not be compatible with the latest Kubeflow versions. The following matrix provides information about compatibility between Kubeflow and Kubernetes versions.
![](https://i.imgur.com/rhYUKgU.png)

2. Change lab Kubernetes cluster from R10(Wistron) machine room to CDC(R530) machine room
* Wistron machine cpu version too old to run kubeflow cpu training container
* Use R530 * 2 to create testing kubernetes cluster
  * OS Ubuntu 16.04
  * Kubernetes v1.15.10
  * Docker 19.06
  * kubeflow v1.0

3. Kubeflow Install
 * kfctl install kubeflow
    * kfctl is the control plane for deploying and managing Kubeflow. The primary mode of deoployment is to use kfctl as a CLI with KFDef configurations for different Kubernetes flavours to deploy and manage Kubeflow. 

Reference:
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)