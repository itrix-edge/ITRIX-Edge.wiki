# Weekly work report:
## ITRIX-Edge and Azure IoT Hub
### Same function
* IoT edge cluster use kubernetes ---> OK
* IoT serving create by k8s deployment ---> OK
* Support ReplicaSet ---> OK
* Self-defined service ---> OK
### Different function
* Self-defined create pod and service yaml ---> NO
* Self-defined pod args and command ---> NO

## IoT Edge Network unstable testing
![](https://i.imgur.com/Vl46Bpu.png)
### The node is disconnected when pod is created
Avoid creating containers on nodes where is disconnected.
![](https://i.imgur.com/qR3HTL7.png)

### The node is disconnected when pod is running
Because the ReplicaSet, the service will be continued by the normal state node.
![](https://i.imgur.com/rOWZnDn.png)

## Open Application Model Survey
### OAM kubernetes runtime install
* Create namespace for OAM runtime controller
```shell=
kubectl create namespace oam-system
```
* Add helm repo
```shell=
helm repo add crossplane-master https://charts.crossplane.io/master/
```
* Install OAM Kubernetes Runtime
You can directly install it without webhook by:
```shell=
helm install oam --namespace oam-system crossplane-master/oam-kubernetes-runtime --devel
```
![](https://i.imgur.com/b7fRhUH.png)

### OAM Examples
* Get examples from OAM project.
```shell=
git clone git@github.com:crossplane/oam-kubernetes-runtime.git	
cd ./oam-kubernetes-runtime
```
* Apply a sample application configuration
```shell=
kubectl apply -f examples/containerized-workload
```
* Verify that the application is running
Check its components:
```shell=
kubectl get components
```
![](https://i.imgur.com/uBX9NsR.png)

* You should also check underlying deployment and service looking like below

![](https://i.imgur.com/DpU4FlI.png)

## Scale devices emulation

**Resources**: 
- Pool #1: Wistron R10 via MAAS, 10 Physical machines. 4 VMs per machine, total of 40 VMs (Ready)
- Pool #2: Wistron R10 via HaaS, 7 Physical machines. (Not Ready)
- Pool #3: Dell Power Edge via MAAS, 9 Physical machines, 9 VMs per machine, total of 72 VMs (Not Ready)

**VM Spec**: 
- Pool #1: 4 CPU Cores, 8GB RAM, 100GB Disk, controlled by MAAS
- Pool #2: 4 CPU Cores, 8GB RAM, 100GB Disk, Manually create & control
- Pool #3: 4 CPU Cores, 8GB RAM, 200GB Disk, controlled by MAAS

After setup all machines, we expect a total of 140 VM nodes.


# Reference
* [oam-kubernetes-runtime](https://github.com/crossplane/oam-kubernetes-runtime)
* [Crossplane](https://crossplane.io/docs/v0.12/getting-started/install-configure.html)

