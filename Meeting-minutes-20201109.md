# Weekly work report:
## Data Consistency
###  Apache Cassandra on premise cloud
### Deploying Cassandra with a StatefulSet
Creating a headless Service for Cassandra
```yaml=
apiVersion: v1
kind: Service
metadata:
  labels:
    app: cassandra
  name: cassandra
spec:
  clusterIP: None
  ports:
  - port: 9042
  selector:
    app: cassandra
```
Using a StatefulSet to create a Cassandra ring
```yaml=
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: cassandra
  labels:
    app: cassandra
spec:
  serviceName: cassandra
  replicas: 3
  selector:
    matchLabels:
      app: cassandra
  template:
    metadata:
      labels:
        app: cassandra
    spec:
      terminationGracePeriodSeconds: 1800
      containers:
      - name: cassandra
        image: gcr.io/google-samples/cassandra:v13
        imagePullPolicy: Always
        ports:
        - containerPort: 7000
          name: intra-node
        - containerPort: 7001
          name: tls-intra-node
        - containerPort: 7199
          name: jmx
        - containerPort: 9042
          name: cql
        resources:
          limits:
            cpu: "500m"
            memory: 1Gi
          requests:
            cpu: "500m"
            memory: 1Gi
        securityContext:
          capabilities:
            add:
              - IPC_LOCK
        lifecycle:
          preStop:
            exec:
              command: 
              - /bin/sh
              - -c
              - nodetool drain
        env:
          - name: MAX_HEAP_SIZE
            value: 512M
          - name: HEAP_NEWSIZE
            value: 100M
          - name: CASSANDRA_SEEDS
            value: "cassandra-0.cassandra.default.svc.cluster.local"
          - name: CASSANDRA_CLUSTER_NAME
            value: "K8Demo"
          - name: CASSANDRA_DC
            value: "DC1-K8Demo"
          - name: CASSANDRA_RACK
            value: "Rack1-K8Demo"
          - name: POD_IP
            valueFrom:
              fieldRef:
                fieldPath: status.podIP
        readinessProbe:
          exec:
            command:
            - /bin/bash
            - -c
            - /ready-probe.sh
          initialDelaySeconds: 15
          timeoutSeconds: 5
        # These volume mounts are persistent. They are like inline claims,
        # but not exactly because the names need to match exactly one of
        # the stateful pod volumes.
        volumeMounts:
        - name: cassandra-data
          mountPath: /cassandra_data
  # These are converted to volume claims by the controller
  # and mounted at the paths mentioned above.
  # do not use these in production until ssd GCEPersistentDisk or other ssd pd
  volumeClaimTemplates:
  - metadata:
      name: cassandra-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: fast
      resources:
        requests:
          storage: 1Gi
---
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: fast
provisioner: k8s.io/minikube-hostpath
parameters:
  type: pd-ssd
```
* Get cassandra statefulest
```shell=
[[root@UE2 developer]# kubectl get statefulset cassandra
NAME        READY   AGE
cassandra   0/3     10s
```
* Get the Pods to see the ordered creation status
```shell=
[root@UE2 developer]# kubectl get pods -l="app=cassandra"
NAME          READY   STATUS    RESTARTS   AGE
cassandra-0   1/1     Running   3          20m
cassandra-1   1/1     Running   4          19m
cassandra-2   1/1     Running   1          14m
```
* Get Cassandra Node Status
```shell=
[root@UE2 developer]# kubectl exec -it cassandra-0 -- nodetool status
Datacenter: DC1-K8Demo
======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  172.17.0.3  163.01 KiB  32           78.2%             14ad8dfd-07bd-4d63-a68f-a2a1689d7cff  Rack1-K8Demo
UN  172.17.0.5  138.35 KiB  32           67.2%             f177144a-3d78-4329-8d6f-dfaa8834bfe3  Rack1-K8Demo
UN  172.17.0.4  218.46 KiB  32           54.6%             40051f7d-b4e4-4df3-909a-f7f3368d39bb  Rack1-K8Demo
```
![](https://i.imgur.com/4DuKBVy.png)

###  Apache Cassandra on GCP
1. Check out this repository or save and upack a ZIP file of this repository.
```shell=
$ git clone https://github.com/GoogleCloudPlatform/compute-cassandra-python.git
$ cd compute-cassandra-python
```
2. Set up authorization. After downloading the Google Cloud SDK, unpack it and execute the included install.sh script. You can set up authorization and setting the default Project ID with:
```shell=
$ gcloud auth login
```
3. Networking firewall rules. If you want to access the cluster over its external ephemeral IP addresses, you should consider opening up port 9160 for the Thrift protocol and 9042 for CQL clients. By default, internal IP traffic is open so no other rules should be necessary. You can open these ports with the following comment (assuming you want to use the 'default' network):
```shell=
$ gcutil addfirewall cassandra-rule --allowed="tcp:9042,tcp:9160" --network="default" --description="Allow external Cassandra Thrift/CQL connections"
```
4. Upload the JRE install file to a Google Cloud Storage bucket. After you have downloaded the JRE 1.7 install file, you will need to upload it to a Google Cloud Storage bucket. Make sure to update tools/common.py to specify your bucket name and adjust the JRE7 variables if needed. The gsutil utility is included in the Cloud SDK. Create a bucket and upload the JRE with:
```shell
$ gsutil mb gs://mybucket
$ gsutil cp jre-7u51-linu-x64.tar.gz gs://mybucket
```
5. Create the new cluster using the provided script.
```shell=
$ ./tools/create_cluster.py
```
* Check Cassandra Node Status
```shell=
david@cassandra-1-db-vm-0:~$ nodetool status
Datacenter: us-central1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  10.128.0.2  103.63 KiB  256          65.1%             9cbd272e-d353-4d88-b153-93e5e0e6865c  b
UN  10.128.0.3  103.65 KiB  256          66.8%             eb781fec-68de-4851-b8da-e967a18725c9  b
UN  10.128.0.4  69.93 KiB  256          68.1%             c08ed4cd-2471-4051-b99c-e77254a4195e  b
```
* Use cqlsh create data
```shell=
cqlsh:tutorialspoint> CREATE TABLE emp(
                  ...    emp_id int PRIMARY KEY,
                  ...    emp_name text,
                  ...    emp_city text,
                  ...    emp_sal varint,
                  ...    emp_phone varint
                  ...    );
cqlsh:tutorialspoint> select * from emp;

 emp_id | emp_city | emp_name | emp_phone | emp_sal
--------+----------+----------+-----------+---------

(0 rows)
cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city, emp_phone, emp_sal) VALUES(1,'ram', 'Hyderabad', 9848022338, 50000);
cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city, emp_phone, emp_sal) VALUES(2,'robin', 'Hyderabad', 9848022339, 40000);
cqlsh:tutorialspoint> INSERT INTO emp (emp_id, emp_name, emp_city, emp_phone, emp_sal) VALUES(3,'rahman', 'Chennai', 9848022330, 45000);
cqlsh:tutorialspoint> SELECT * FROM emp;

 emp_id | emp_city  | emp_name | emp_phone  | emp_sal
--------+-----------+----------+------------+---------
      1 | Hyderabad |      ram | 9848022338 |   50000
      2 | Hyderabad |    robin | 9848022339 |   40000
      3 |   Chennai |   rahman | 9848022330 |   45000

(3 rows)
cqlsh:tutorialspoint> exit

david@cassandra-1-db-vm-0:~$ nodetool status
Datacenter: us-central1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address     Load       Tokens       Owns (effective)  Host ID                               Rack
UN  10.128.0.2  75.32 KiB  256          100.0%            9cbd272e-d353-4d88-b153-93e5e0e6865c  b
UN  10.128.0.3  75.34 KiB  256          100.0%            eb781fec-68de-4851-b8da-e967a18725c9  b
UN  10.128.0.4  92 KiB     256          100.0%            c08ed4cd-2471-4051-b99c-e77254a4195e  b
```
![](https://i.imgur.com/swRq4YD.png)

### Mutiple Cassandra Cluster Operation
#### CassKop - Cassandra Kubernetes operator
CassKop, the Cassandra Kubernetes operator makes it easy to run Apache Cassandra on Kubernetes. Apache Cassandra is a popular, free, open-source, distributed wide column store, NoSQL database management system. The operator allows to easily create and manage racks and data centers aware Cassandra clusters.
![](https://i.imgur.com/AYx7NeE.png)

#### DataStax brings Apache Cassandra as a service to Google Cloud
DataStax is a hybrid database-as-a-service built on Apache Cassandra™. Over 450 data-driven enterprises use DataStax to grow their business with data.

Example: DataStax Astra Cassandra as a Service topology deployed on Google Cloud, using OSS Kubernetes Operator to deploy Apache Cassandra across three Google Cloud zones.
![](https://i.imgur.com/K2MgTII.png)

# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)
* [DataStax](https://www.datastax.com/)
* [CassKop](https://github.com/Orange-OpenSource/casskop)