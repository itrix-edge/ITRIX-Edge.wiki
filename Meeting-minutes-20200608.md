Weekly work report:

Kubeflow
1.  Kubeflow Install
* Use R530 * 2 to create testing kubernetes cluster
  * OS Ubuntu 16.04
  * Kubernetes v1.15.10
  * Docker 19.06
  * kubeflow v1.0.2

* Kubeflow install status 
  * Kubeflow pod ---> OK
    ![](https://i.imgur.com/F0cntgO.png)
  * Kubeflow dynamic storageclass ---> OK
    ![](https://i.imgur.com/B3ybdDQ.png)
  * kubeflow pv & pvc ---> OK
    ![](https://i.imgur.com/HuXbbwt.png)

* Kubeflow Service
  * Istio Service
    ![](https://i.imgur.com/8G7ZJZj.png)
  * Kubeflow Central Dashboard
    ![](https://i.imgur.com/RJzjuzT.png)
    ![](https://i.imgur.com/m5fGYTR.png)
 
* Kubeflow Installation Guide
  * [kubeflow install](https://github.com/itrix-edge/ITRIX-Edge/blob/master/docs/KubeFlow_Install.md)

Reference:
* [kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)