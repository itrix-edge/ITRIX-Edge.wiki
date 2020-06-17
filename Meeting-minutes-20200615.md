Weekly work report:

Kubeflow pipline

A pipeline with the following tasks:
  * Preprocess: This task prepares the training data.
  * Train: This task uses the preprocessed training data to train the model.
  * Predict: This task deploys the trained model as an ML service and gets predictions for the testing dataset.
  * Confusion matrix: This task uses the output of the prediction task to build a confusion matrix.
  * ROC: This task uses the output of the prediction task to perform ROC analysis.
![](https://i.imgur.com/r9oHXLD.png)

* Pipline flow
![](https://i.imgur.com/LUXjceo.png)

* Pipline flow yaml
![](https://i.imgur.com/kozzhp6.png)

* Run pipline
![](https://i.imgur.com/1zygLI7.png)

* Run pipline status
![](https://i.imgur.com/XLE5pNl.png)

* Run pipline result
![](https://i.imgur.com/3cSLmma.png)

* Upload pipline
![](https://i.imgur.com/v3pAz5l.png)

Reference:
* [kubeflow](https://www.kubeflow.org/docs/started/k8s/overview/#minimum-system-requirements)