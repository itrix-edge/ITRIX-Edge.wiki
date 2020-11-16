# Weekly work report:
## Data Consistency
## DataStax Enterprise (DSE) on Google Kubernetes Engine (GKE)
### IMPORTANT NOTE
There are minimum cluster requirements that MUST be met for the deployment to succeed. Please ensure you have a GKE cluster meeting these minimums before deploying. The requirements are >5 nodes of instance type n1-standard-4 with at least 60GB of disk size for each DSE node in either options above.
### Installation
You can either choose to deploy DSE via GCP Marketplace here or follow the instructions below. Once complete, you can proceed to the next section to verify your deployment status.
This is a sample command to create a GKE clsuter with GKE cluster version 1.10.9-gke.5 in us-west1-b zone:
```shell=
$ gcloud container clusters create k8-10-9-5-gke-n1-std-4 \
  --cluster-version=1.10.9-gke.5 \
  --zone us-west1-b \
  --machine-type n1-standard-4  \
  --num-nodes 5
```
This is a sample command for a GKE cluster named k8-10-9-5-gke-n1-std-4 in us-west1-b zone:
```shell=
$ gcloud container clusters get-credentials k8-10-9-5-gke-n1-std-4 --zone us-west1-b
```
Run the following command to download the repo source to deploy DSE:
```shell=
$ git clone https://github.com/DSPN/click-to-deploy-dse-gke
$ cd click-to-deploy-dse-gke
```
Run the following command to deploy DSE:
```shell=
$ export APP_INSTANCE_NAME=dse
$ export NAMESPACE=default
$ kubectl config set-context $(kubectl config current-context) --namespace=$NAMESPACE
$ helm template ./dse -n $APP_INSTANCE_NAME --namespace $NAMESPACE > expanded.yaml
$ kubectl apply -f expanded.yaml
```
### Verify the status of your DataStax Enterprise deployment
If your deployment is successful, you can check the status of your DataStax Enterprise cluster using the nodetool status command as follows:
```shell=
$ kubectl exec -it "${APP_INSTANCE_NAME}-dse-server-0" --namespace "${NAMESPACE}" nodetool status
```
Sample output for a 3-node DSE cluster as shown below:
```shell=
Datacenter: DC1
===============
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Tokens       Owns    Host ID                               Rack
UN  10.76.0.6  78.6 MiB   256          ?       ecdfee05-2cca-4483-8899-e95a5d974437  RAC1
UN  10.76.2.7  77.33 MiB  256          ?       4faae502-4666-4e8e-ae48-ae0728239db5  RAC1
UN  10.76.1.3  75.77 MiB  256          ?       cabc9e2a-60df-45ce-86cd-87161fa6adaa  RAC1
```
![](https://i.imgur.com/6UFClaA.png)

### Accessing DataStax Enterprise cloud database via cqlsh
You can run the following commands to access your DataStax Enterprise server via cqlsh as follows:
```shell=
$ kubectl exec -it "${APP_INSTANCE_NAME}-dse-server-0" --namespace "${NAMESPACE}" /bin/bash
$ cqlsh
```
### Accessing Opscenter
Find the EXTERNAL-IP of ${APP_INSTANCE_NAME}-dse-server-opsc-ext-lb using "kubectl get service" and point your browser at the URL as follows:
```shell=
SERVICE_IP=$(kubectl get \
  --namespace "${NAMESPACE}" \
  svc "${APP_INSTANCE_NAME}-dse-server-opsc-ext-lb" \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

echo "https://${SERVICE_IP}:8443"
```
The OpsCenter instance uses a self-signed SSL certificate, so you will need to accept the certificate exception before you can see the OpsCenter's login page. Then log in using username, "admin" and password produced by running the following command:
```shell=
echo -n `(kubectl get \
  --namespace "${NAMESPACE}" \
  secret "${APP_INSTANCE_NAME}-dse-server-opsc-admin-pwd-secret" \
  -o jsonpath='{.data.password}')` \
  | base64 --decode | awk '{ print $1; }'
```
![](https://i.imgur.com/NhGSpf8.png)

# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)
* [DataStax](https://www.datastax.com/)
* [CassKop](https://github.com/Orange-OpenSource/casskop)