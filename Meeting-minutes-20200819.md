# Weekly work report:
## Deploy Azure IoT Edge on Kubernetes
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

# View the logs from the simlulated temperature sensor module
kubectl logs -n helloworld replace-with-temp-sensor-pod-name simulatedtemperaturesensor
```
![](https://i.imgur.com/WVMDRmq.png)
![](https://i.imgur.com/nPZ2gGo.png)

## Deploy TFServing using Azure IoT Edge on Kubernetes
* Set TFServing Json on Azure Iot Edge
![](https://i.imgur.com/LGKG3Tz.png)
* Module status
![](https://i.imgur.com/mPF9TOp.png)
* K8s cluster status
![](https://i.imgur.com/sHH3Gmf.png)
*K8s pod status
![](https://i.imgur.com/5nMP0gd.png)

# Reference:
[iotedge-k8s-doc](https://microsoft.github.io/iotedge-k8s-doc/examples/helloworld.html)