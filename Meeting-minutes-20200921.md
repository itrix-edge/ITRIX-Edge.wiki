# Weekly work report:
### OAM Component
* Kubernetes resource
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
* Other kind component
```yaml=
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
```
![](https://i.imgur.com/vPgjrZL.png)

### Use OAM to model Knative Serving and Scaling
* [Issues 534](https://github.com/oam-dev/rudr/issues/534)
In context of serverless, OAM and Knative are complementary to each other:
* Knative works on vertical dimension:
  * defines abstractions for serverless workload (serving, scaling etc) and map them to K8s resources
* OAM/Rudr works on the horizontal dimension:
  * organizes and manages abstractions for better interoperability and manageability so platform builder could assemble them into a user facing serverless platform.
* Example [Knative_with_Cloud_Resource_App](https://github.com/oam-dev/samples/tree/master/6.Knative_with_Cloud_Resource_App)

### Knative on On-Premise Kubernetes Cluster
#### Install Knative and OAM
* Knative status
![](https://i.imgur.com/ZLMA7kv.png)
* OAM status
![](https://i.imgur.com/UsDeqtx.png)
#### Knative on On-Premise Kubernetes Cluster
* Demo service
![](https://i.imgur.com/0f0yWJI.png)
* CoreDns could not resolve the hostname of example.com
![](https://i.imgur.com/A2vgY5z.png)

# Reference
* [oam-kubernetes-runtime](https://github.com/crossplane/oam-kubernetes-runtime)
* [knative](https://knative.dev/docs/)