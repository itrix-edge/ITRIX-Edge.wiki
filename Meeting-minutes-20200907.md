# Weekly work report:
## Crossplane Survey and Testing
### Install Crossplane
Use Helm 3 to install the latest official alpha release of Crossplane, suitable for community use and testing:
```shell=
kubectl create namespace crossplane-system

helm repo add crossplane-alpha https://charts.crossplane.io/alpha

# Kubernetes 1.15 and newer versions
helm install crossplane --namespace crossplane-system crossplane-alpha/crossplane

# Kubernetes 1.14 and older versions
helm install crossplane --namespace crossplane-system crossplane-alpha/crossplane --disable-openapi-validation
```

### Install Crossplane CLI
The Crossplane CLI adds a set of kubectl crossplane commands to simplify common tasks:
```shell=
curl -sL https://raw.githubusercontent.com/crossplane/crossplane-cli/master/bootstrap.sh | bash
```
![](https://i.imgur.com/mPwpUne.png)

### Install Azure Provider
```shell=
PACKAGE=crossplane/provider-azure:v0.11.0
NAME=provider-azure

kubectl crossplane package install --cluster --namespace crossplane-system ${PACKAGE} ${NAME}
```
### Get Azure Principal Keyfile
```shell=
# create service principal with Owner role
az ad sp create-for-rbac --sdk-auth --role Owner > "creds.json"

# add Azure Active Directory permissions
AZURE_CLIENT_ID=$(jq -r ".clientId" < "./creds.json")

RW_ALL_APPS=1cda74f2-2616-4834-b122-5cb1b07f8a59
RW_DIR_DATA=78c8a3c8-a07e-4b9e-af1b-b5ccab50a175
AAD_GRAPH_API=00000002-0000-0000-c000-000000000000

az ad app permission add --id "${AZURE_CLIENT_ID}" --api ${AAD_GRAPH_API} --api-permissions ${RW_ALL_APPS}=Role ${RW_DIR_DATA}=Role
az ad app permission grant --id "${AZURE_CLIENT_ID}" --api ${AAD_GRAPH_API} --expires never > /dev/null
az ad app permission admin-consent --id "${AZURE_CLIENT_ID}"
```
### Create a Provider Secret
```shell=
kubectl create secret generic azure-creds -n crossplane-system --from-file=key=./creds.json
```
### Configure the Provider
Create the following provider.yaml:
```yaml=
apiVersion: azure.crossplane.io/v1alpha3
kind: Provider
metadata:
  name: azure-provider
spec:
  credentialsSecretRef:
    namespace: crossplane-system
    name: azure-creds
    key: key
```
Then apply it:
```shell=
kubectl apply -f provider.yaml
```

### Install Crossplane on R530 Cluster
![](https://i.imgur.com/pW0I36l.png)

### Install Crossplane on Azure Kubernetes
![](https://i.imgur.com/ZuJlI8j.png)

### Install Crossplane-CLI on Azure Kubernetes
![](https://i.imgur.com/nZ27avQ.png)

## IoT Edge Network unstable testing (Cluster network unstable)
![](https://i.imgur.com/PngHDAV.png)

# Reference
* [oam-kubernetes-runtime](https://github.com/crossplane/oam-kubernetes-runtime)
* [Crossplane](https://crossplane.io/docs/v0.12/getting-started/install-configure.html)


