# Weekly work report:
## Deploy Azure IoT Edge on Xavier Arm Architecture Kubernetes 
### Setup steps
* 1. Register an IoT Edge device and deploy the simulated temperature sensor module. Be sure to note the device's connection string.
* 2. Create a Kubernetes namespace to install the edge deployment into.
```shell=
kubectl create ns helloworld
```
* 3. Install IoT Edge Custom Resource Definition (CRD).
```shell=
helm install --repo https://edgek8s.blob.core.windows.net/staging edge-crd edge-kubernetes-crd  
```
* 4. Deploy the edge workload into the previously created K8s namespace.
```shell=
# Store the device connection string in a variable (enclose in single quotes)
export connStr='replace-with-device-connection-string-from-step-1'

# Install edge deployment into the created namespace
helm install --repo https://edgek8s.blob.core.windows.net/staging edge1 edge-kubernetes \
  --namespace helloworld \
  --set "provisioning.deviceConnectionString=$connStr"
```
* 5. In a couple of minutes, you should see the workload modules defined in the edge deploymentment running as pods along with edgeagent and iotedged. Confirm this using:
```shell=
kubectl get pods -n helloworld
```
![](https://i.imgur.com/fBGWtp7.png)

## Deploy TFServing from Azure to Xavier Kubernetes cluster
### Use Azure Web UI Deploy TfServing
![](https://i.imgur.com/nNtiu88.png)

### TFServing status
![](https://i.imgur.com/iTqJcKs.png)
![](https://i.imgur.com/vTXfkkA.png)

### TFServing Service status
![](https://i.imgur.com/ETVuu60.png)

### Note Serving Service on Azure IoT Edge
* Support pv storage or use config map to set volumes
* Can use Service type Loadbalance and NodePort
* Can't set k8s container args and running command

## IoT Edge Network unstable testing
![](https://i.imgur.com/Vm4CtKH.png)

## Scale staging environment deployment
### Hardware selection
* R10 Rack: Small (10 nodes, x64 hosts with BMC), up to 20 virtual nodes

### Machine Provisioning
1. Physical: MAAS (install OS on bare material)
2. OS: Ansible-MAAS (configure KVM on top of OS, install VM OS on KVM)
3. VM on KVM: Kubespray (install individual kubernetes clusters on VM)

After provisioning, we should have 20 virtual nodes for the Azure IoT Edge experiment, each node runs a single-node kubernetes cluster.

# Reference:
[iotedge-k8s-doc](https://microsoft.github.io/iotedge-k8s-doc/examples/helloworld.html)


