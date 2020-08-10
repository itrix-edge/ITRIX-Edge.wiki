# Weekly work report:

## Installing IoT Edge on Nvidia Xavier Devices
ARM64 builds of IoT Edge are currently being offered in preview and will eventually go into General Availability. We will make use of the ARM64 builds to ensure that we get the best performance out of our IoT Edge solutions.
```shell=
# You can copy the entire text from this code block and 
# paste in terminal. The comment lines will be ignored.

# Download and install the standard libiothsm implementation
curl -L https://github.com/Azure/azure-iotedge/releases/download/1.0.8-rc1/libiothsm-std_1.0.8.rc1-1_arm64.deb -o libiothsm-std.deb && sudo dpkg -i ./libiothsm-std.deb

# Download and install the IoT Edge Security Daemon
curl -L https://github.com/Azure/azure-iotedge/releases/download/1.0.8-rc1/iotedge_1.0.8.rc1-1_arm64.deb -o iotedge.deb && sudo dpkg -i ./iotedge.deb

# Run apt-get fix
sudo apt-get install -f
```
## Provisioning the IoT Edge Runtime on Nvidia Jetson Devices
To manually provision a device, you need to provide it with a device connection string that you can create by registering a new IoT Edge device in your IoT hub.
```shell=
sudo nano /etc/iotedge/config.yaml

provisioning:
  source: "manual"
  device_connection_string: "<ADD DEVICE CONNECTION STRING HERE>"

# provisioning: 
#   source: "dps"
#   global_endpoint: "https://global.azure-devices-provisioning.net"
#   scope_id: "{scope_id}"
#   registration_id: "{registration_id}"

agent:
  name: "edgeAgent"
  type: "docker"
  env: {}
  config:
    image: "mcr.microsoft.com/azureiotedge-agent:1.0.8-rc1"
    auth: {}
```

### Xavier IoT Edge Status
![](https://i.imgur.com/Au0tHqM.png)

### Azure IoT Edge
![](https://i.imgur.com/X7D1VtF.png)

### Azure IoT Edge Message Usage
![](https://i.imgur.com/3o0d37e.png)

## Developing IoT Edge Modules on Nvidia Jetson Using Visual Studio Code
Technically, an IDE is not required, but to get the smoothest developer experience it is highly recommended. Visual Studio Code is an officially supported IDE which allows for the installation of IoT Edge extensions to aid in development.

It is important to note that while VS Code offers pre-built binaries for Linux, Mac, and Windows it does not provide 64-bit ARM builds suited for Nvidia Jetson devices. This is okay though because VS Code is open-source so we can build the IDE from source on the device itself. 

```shell=
curl -L https://github.com/toolboc/vscode/releases/download/1.32.3/code-oss_1.32.3-arm64.deb -o code-oss_1.32.3-arm64.deb

sudo dpkg -i code-oss_1.32.3-arm64.deb
```
start the IDE with:
```shell=
code-oss
```
![](https://i.imgur.com/a3iNOAy.png)

## Create Module on Edge Device
Configure a deployment manifest
```json=
{
  "modulesContent": {
    "$edgeAgent": {
      "properties.desired": {
        "schemaVersion": "1.0",
        "runtime": {
          "type": "docker",
          "settings": {
            "minDockerVersion": "v1.25",
            "loggingOptions": "",
            "registryCredentials": {}
          }
        },
        "systemModules": {
          "edgeAgent": {
            "type": "docker",
            "settings": {
              "image": "mcr.microsoft.com/azureiotedge-agent:1.0.8-rc1",
              "createOptions": "{}"
            }
          },
          "edgeHub": {
            "type": "docker",
            "status": "running",
            "restartPolicy": "always",
            "settings": {
              "image": "mcr.microsoft.com/azureiotedge-hub:1.0.8-rc1",
              "createOptions": "{\"HostConfig\":{\"PortBindings\":{\"443/tcp\":[{\"HostPort\":\"443\"}],\"5671/tcp\":[{\"HostPort\":\"5671\"}],\"8883/tcp\":[{\"HostPort\":\"8883\"}]}}}"
            }
          }
        },
        "modules": {
          "TFServing": {
            "version": "1.0",
            "type": "docker",
            "status": "running",
            "restartPolicy": "always",
            "settings": {
              "image": "emacski/tensorflow-serving:latest-linux_arm64",
              "createOptions": "{\"HostConfig\":{\"PortBindings\":{\"443/tcp\":[{\"HostPort\":\"443\"}],\"8501/tcp\":[{\"HostPort\":\"8501\"}]}}}"
            }
          }
        }
      }
    },
    "$edgeHub": {
      "properties.desired": {
        "schemaVersion": "1.0",
        "routes": {
            "route": "FROM /messages/* INTO $upstream"
        },
        "storeAndForwardConfiguration": {
          "timeToLiveSecs": 7200
        }
      }
    },
    "TFServing": {
      "properties.desired": {}
    }
  }
}
```
![](https://i.imgur.com/msFGwas.png)

## Try Set Azure IoT Edge Modules
![](https://i.imgur.com/mIcRuR2.png)
![](https://i.imgur.com/bxFYvG4.png)
![](https://i.imgur.com/ustnH8y.png)
![](https://i.imgur.com/wHV67st.png)
![](https://i.imgur.com/8sOAhbq.png)

## Reference:
[Azure IoT Edge](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-deploy-modules-vscode)
[Getting Started with IoT Edge Development on Nvidia Jetson Devices](https://dev.to/azure/getting-started-with-iot-edge-development-on-nvidia-jetson-devices-2dfl)
