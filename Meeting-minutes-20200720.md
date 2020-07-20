# Weekly work report:

## Demo環境建置
### 硬體建置
* 放置Edge cluster至lab116
* 網路VPN設定
### 軟體建置
* pre-setup
* kubespray-kubernetes
* update kernel
* k8s-device-plugin 
* edge-client-agent

## Kubeflow pipeline與Edge Cluster整合
### Kubeflow serving model deployed pipeline
```python=
#!/usr/bin/env python3

import kfp
from kfp import dsl

def deployed_model_op(url, key):
    return dsl.ContainerOp(
        name='Deployed - Model',
        image='google/cloud-sdk:279.0.0',
        command=['sh', '-c'],
        arguments=['curl -X POST -k -v http://$0:9000/v1/key/$1" | tee $2', url, key, '/tmp/results.txt'],
        file_outputs={
            'data': '/tmp/results.txt',
        }
    )

def echo2_op(text1):
    return dsl.ContainerOp(
        name='echo',
        image='library/bash:4.4.23',
        command=['sh', '-c'],
        arguments=['echo "Text 1: $0"', text1]
    )


@dsl.pipeline(
  name='Deployed pipeline',
  description='Trigger edge cluster to get model and prints the concatenated result.'
)
def download_and_join(
    url='',
    key='',
):

    deployed_task = deployed_model_op(url, key)

    echo_task = echo2_op(deployed_task.output)

if __name__ == '__main__':
    kfp.compiler.Compiler().compile(download_and_join, __file__ + '.yaml')

```
### Serving yaml example
#### Serving Service
```yaml=
{
  "apiVersion": "v1",
  "kind": "Service",
  "metadata": {
    "labels": {
      "app": "tf-serving"
    },
    "name": "tf-serving-service",
    "namespace": "default"
  },
  "spec": {
    "ports": [
      {
        "name": "grpc-tf-serving",
        "port": 9000,
        "targetPort": 9000
      },
      {
        "name": "http-tf-serving",
        "port": 8500,
        "targetPort": 8500,
        "nodePort": 30005
      }
    ],
    "selector": {
      "app": "tf-serving",
      "type": "NodePort"
    }
  }
}
```

#### Serving pod
```yaml=
{
  "apiVersion": "apps/v1",
  "kind": "Deployment",
  "metadata": {
    "labels": {
      "app": "tf-serving"
    },
    "name": "tf-serving",
    "namespace": "default"
  },
  "spec": {
    "selector": {
      "matchLabels": {
        "app": "tf-serving"
      }
    },
    "template": {
      "metadata": {
        "labels": {
          "app": "tf-serving",
          "version": "v1"
        }
      },
      "spec": {
        "containers": [
          {
            "args": [
              "--port=9000",
              "--rest_api_port=8500",
              "--model_name=half_plus_two",
              "--model_base_path=/var/data/serving/tensorflow_serving/servables/tensorflow/testdata/saved_model_half_plus_two_cpu"
            ],
            "command": [
              "/usr/bin/tensorflow_model_server"
            ],
            "image": "emacski/tensorflow-serving:latest-linux_arm64",
            "imagePullPolicy": "IfNotPresent",
            "livenessProbe": {
              "initialDelaySeconds": 30,
              "periodSeconds": 30,
              "tcpSocket": {
                "port": 9000
              }
            },
            "name": "tf-serving",
            "ports": [
              {
                "containerPort": 9000
              },
              {
                "containerPort": 8500
              }
            ],
            "resources": {
              "limits": {
                "cpu": "1",
                "memory": "2Gi"
              },
              "requests": {
                "cpu": "1",
                "memory": "1Gi"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/data",
                "name": "config-volume"
              }
            ]
          }
        ],
        "volumes": [
          {
            "name": "config-volume",
            "hostPath": {
              "path": "/var/data",
              "type": "Directory"
            }
          }
        ]
      }
    }
  }
}
```
### Edge Client API test
![](https://i.imgur.com/xdQjQX3.png)
