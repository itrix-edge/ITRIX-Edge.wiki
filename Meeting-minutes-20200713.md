# Weekly work report:

## Create kubeflow pipeline to trigger edge cluster to get model
### kubeflow pipeline 
```python=
#!/usr/bin/env python3

import kfp
from kfp import dsl

def deployed_model_op(url, options, key, value, deploymentoption):
    return dsl.ContainerOp(
        name='Deployed - Model',
        image='google/cloud-sdk:279.0.0',
        command=['sh', '-c'],
        arguments=['curl -X GET -k $0 -H "options: $1" -H "key: $2" -H "value: $3" -H "deploymentoption: $4"', url, options, key, value, deploymentoption],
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
  name='Parallel pipeline',
  description='Trigger edge cluster to get model and prints the concatenated result.'
)
def download_and_join(
    url1='',
	options1='',
	key1='', 
	value1='', 
	deploymentoption1=''
):

    deployed1_task = deployed_model_op(url1, options1, key1, value1, deploymentoption1)

    echo_task = echo2_op(deployed1_task.output)

if __name__ == '__main__':
    kfp.compiler.Compiler().compile(download_and_join, __file__ + '.yaml')
```
### Compile the kubeflow pipeline python
```shell=
$ dsl-compile --py test.py --output test.tar.gz
```
### Upload to kubeflow UI
![](https://i.imgur.com/slJbjqy.png)

## Reference:
* [Kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/)