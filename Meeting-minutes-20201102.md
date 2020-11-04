# Weekly work report:
## Data Consistency
###  Apache Cassandra
Cassandra是一個分佈式的NoSQL數據庫，它最大的特點就是完全去中心化，不像MySQL、MongoDB主從備份的模式，也不像HBase、HDFS有不同類型的節點。整個Cassandra集羣就是一個由P2P協議組織起來的網絡，消除了所有的單點故障。
* 跨資料中心的支持。
* 對稱式點對點設計。
* 資料最終一致性 (eventual consistency)。
* 無資料概要限制 (schemaless)。

Cassandra 支援不同等級的讀取一致性，應用需要在「一致性 (consistency)」與「可用性 (availability)」之間按照需求決定。
Example: 選擇consistency的程度，例如確保2個data node的資料都被更新了才return 成功或是全部都更新了才回傳成功。
![](https://i.imgur.com/GWZggEy.png)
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
[root@k8s-master1 cassandra]# kubectl get statefulset cassandra
NAME        READY   AGE
cassandra   0/3     10s
```
* Get the Pods to see the ordered creation status
```shell=
[root@k8s-master1 cassandra]# kubectl get pods -l="app=cassandra"
NAME          READY   STATUS              RESTARTS   AGE
cassandra-0   0/1     ContainerCreating   0          82s
```
* Describe cassandra pod 
```shell=
[root@k8s-master1 cassandra]# kubectl describe pod cassandra-0
Events:
  Type     Reason       Age   From                  Message
  ----     ------       ----  ----                  -------
  Normal   Scheduled    2m5s  default-scheduler     Successfully assigned default/cassandra-0 to k8s-master3
  Warning  FailedMount  2s    kubelet, k8s-master3  Unable to mount volumes for pod "cassandra-0_default(eb21e368-1ac3-42ee-a602-aa528e91f431)": timeout expired waiting for volumes to attach or mount for pod "default"/"cassandra-0". list of unmounted volumes=[cassandra-data]. list of unattached volumes=[cassandra-data default-token-9vf45]
```

### K8S volumeClaimTemplates vs Persistent Volume Claim
* Persistent Volume Claim: Sometimes, we need the configuration to persist so that when the pod restarts the same configuration can be applied. We typically request a Persistent Volume Claim (PVC) through the storage provider to create the Persistent Volume (PV), and we can mount it to the pod container.
* volumeClaimTemplates: To allow the application to be able to scale horizontally, we have to change the type of workload from Deployment to StatefulSet to make the stateful app work. Specifically to the volume part, StatefulSet provides a key named as volumeClaimTemplates . With that, you can request the PVC from the storage class dynamically.

# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)