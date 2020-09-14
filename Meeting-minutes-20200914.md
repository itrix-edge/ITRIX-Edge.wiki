# Weekly work report:
## CrossPlane Use Cloud Resource
Example Relational Database Service (RDS)
* CrossPlane
```yaml=
---
apiVersion: core.oam.dev/v1alpha2
kind: Component
metadata:
  name: data-api-database
spec:
  workload:
    apiVersion: database.example.org/v1alpha1
    kind: PostgreSQLInstanceRequirement
    metadata:
      name: app-postgresql
    spec:
      parameters:
        storageGB: 20
      compositionSelector:
        matchLabels:
          guide: quickstart
  parameters:
  - name: database-secret
    description: Secret to which to write PostgreSQL database connection details.
    required: true
    fieldPaths:
    - spec.writeConnectionSecretToRef.name
  - name: database-provider
    description: |
      Cloud provider that should be used to create a PostgreSQL database.
      Either alibaba, aws, azure, or gcp.
    fieldPaths:
    - spec.compositionSelector.matchLabels.provider
---
```
* OAM use Local Storage
```yaml=
apiVersion: core.oam.dev/v1alpha2
kind: Component
metadata:
  name: tracker-postgres-db
spec:
  workload:
    apiVersion: core.oam.dev/v1alpha2
    kind: ContainerizedWorkload
    metadata:
      name: db-workload
    spec:
      osType: linux
      arch: amd64
      containers:
        - name: postgres
          image: docker.io/postgres:9.6.17-alpine
          env:
            - name: POSTGRES_USER
              value: "postgres"
            - name: POSTGRES_PASSWORD
              value: "dbpassword"
            - name: POSTGRES_DB
              value: "hackfest"
          ports:
            - name: postgres
              containerPort: 5432
              protocol: TCP
          readinessProbe:
            exec:
              command:
                - echo
            failureThreshold: 6
            initialDelaySeconds: 5
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 5
          livenessProbe:
            exec:
              command:
                - echo
            failureThreshold: 6
            initialDelaySeconds: 30
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 5   
  parameters:
    - name: dbuser
      description: database username
      required: false
      fieldPaths:
      - spec.containers[0].env[0].value 
    - name: dbpassword
      description: database password
      required: false
      fieldPaths:
      - spec.containers[0].env[1].value 
    - name: database
      description: new database
      required: false
      fieldPaths:
      - spec.containers[0].env[2].value 
```
## CrossPlane Azure API
![](https://i.imgur.com/DSpYZTZ.png)

## CrossPlane Install Status
### Install Crossplane on R530 Cluster
![](https://i.imgur.com/pW0I36l.png)

### Install Crossplane on Azure Kubernetes
![](https://i.imgur.com/ZuJlI8j.png)

### Install Crossplane-CLI on Azure Kubernetes
![](https://i.imgur.com/nZ27avQ.png)

### Install Crossplane on GCP Kubernetes
![](https://i.imgur.com/oKb4te4.png)

### Install Crossplane-CLI on GCP Kubernetes
![](https://i.imgur.com/LMZRysE.png)

# Reference
* [oam-kubernetes-runtime](https://github.com/crossplane/oam-kubernetes-runtime)
* [Crossplane](https://crossplane.io/docs/v0.12/getting-started/install-configure.html)
