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
    * Ksonnet 是一個命令工具，可以更輕鬆地管理由多個組件組成的複雜部署，簡化編寫和部署 Kubernetes 配置。 
  * kfctl install kubeflow
    * kfctl is the control plane for deploying and managing Kubeflow. The primary mode of deoployment is to use kfctl as a CLI with KFDef configurations for different Kubernetes flavours to deploy and manage Kubeflow. 

3. Note
```shell=
$ kubectl -n kubeflow get po -o wide                
ambassador-868d5dbdc4-5fgdw                 3/3       Running            0          7m        10.244.2.90    k8s-g3    <none>
ambassador-868d5dbdc4-qcp5z                 3/3       Running            1          7m        10.244.5.78    k8s-g11   <none>
ambassador-868d5dbdc4-x9bfc                 3/3       Running            0          7m        10.244.3.96    k8s-g2    <none>
argo-ui-84464bd59c-hmhmd                    1/1       Running            0          7m        10.244.4.89    k8s-g1    <none>
centraldashboard-c76877875-nqbhg            1/1       Running            0          7m        10.244.3.97    k8s-g2    <none>
modeldb-backend-58969447f6-z2xmf            1/1       Running            1          11s       10.244.3.102   k8s-g2    <none>
modeldb-db-57b855f5b7-dw5s6                 1/1       Running            0          7m        10.244.5.79    k8s-g11   <none>
modeldb-frontend-769d5bdd66-njkqs           1/1       Running            0          7m        10.244.3.99    k8s-g2    <none>
spartakus-volunteer-5bfd5876fb-b86h5        1/1       Running            0          7m        10.244.2.91    k8s-g3    <none>
studyjob-controller-56588dc6f9-shg72        1/1       Running            0          7m        10.244.3.101   k8s-g2    <none>
tf-hub-0                                    1/1       Running            0          7m        10.244.4.86    k8s-g1    <none>
tf-job-dashboard-7777b6bf-qltfc             1/1       Running            0          7m        10.244.3.98    k8s-g2    <none>
tf-job-operator-v1alpha2-5c5b4dcfdf-x5rkv   1/1       Running            0          7m        10.244.4.87    k8s-g1    <none>
vizier-core-5584ccbd8-l2bxr                 0/1       CrashLoopBackOff   4          7m        10.244.5.80    k8s-g11   <none>
vizier-db-547967c899-mf988                  0/1       Pending            0          7m        <none>         <none>    <none>
vizier-suggestion-grid-8547dbb55b-k8tw6     1/1       Running            0          7m        10.244.4.90    k8s-g1    <none>
vizier-suggestion-random-d7c5cd68b-7p9nz    1/1       Running            0          7m        10.244.3.100   k8s-g2    <none>
workflow-controller-5c95f95f58-d9plp        1/1       Running            0          7m        10.244.4.88    k8s-g1    <none>
```
vizier狀態為Pending，失敗的原因是PersistentVolume未分配給vizer-db。所以vizier-db正在等待並且未能啟動vizier-core。

Provisioning of Persistent Volumes in Kubernetes 
Note that you can skip this step if you have a dynamic volume provisioner already installed in your cluster.

If you don’t have one:

* You can choose to create PVs manually after deployment of Kubeflow.
* Or install a dynamic volume provisioner like Local Path Provisioner. Ensure that the StorageClass used by this provisioner is the default StorageClass.

Relate Issues:

[Kubeflow on arm64](https://github.com/kubeflow/kubeflow/issues/2337)
[kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)

