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
