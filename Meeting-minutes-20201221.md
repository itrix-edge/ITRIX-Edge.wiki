# Weekly work report:
## Data Consistency
###  Apache Cassandra
| 方案一 Cassandra on premise cloud  | 方案二 Cassandra on public cloud (GCP、Azure、AWS) | 方案三 Cassandra on premise cloud and use cloud storage|
| -------- | -------- | -------- |
| 優點: 系統及Storage皆由自己的維運人員管理，可調整性較高，資料皆存於私人資料庫中，對於資料保護較為安全    | 優點: 系統及Storage皆由雲託管，部屬容易，且直接就具有管理頁面可視化管理   | 優點: 管理系統皆在premise cloud可調性也較高     |
| 缺點: 需要部分硬體成本，並且需要實體空間存放機器以及需要花費時間建置    | 缺點: 雲端託管及資料庫儲存空間有用量成本，若未掌控好用量成本負擔較大，資安問題須控管     | 缺點: 雲端資料庫成本需要掌控，若未掌控好用量成本負擔較大，資安問題須控管    |

### Apache Cassandra on premise cloud with local pv & pvc
![](https://i.imgur.com/t14JQBk.png)
#### Manual PV
```shell=
$ kubectl create -f manual-pv.yaml
```
```yaml=
manual-pv.yaml

apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 50Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-storage-1
  local:
    path: /mnt/disks/ssd1
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - key: kubernetes.io/k8s-worker-r530
          operator: In
          values:
          - k8s-worker-r530
```

#### Cassandra SVC
```shell=
$ kubectl create -f cassandra-service.yaml
```
```yaml=
cassandra-service.yaml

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
#### Cassandra Controller
```shell=
$ kubectl create -f cassandra-controller.yaml
```
```yaml=
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: cassandra
  labels:
    app: cassandra
spec:
  serviceName: cassandra
  replicas: 1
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
      storageClassName: local-storage-1
      resources:
        requests:
          storage: 1Gi
```
![](https://i.imgur.com/u8hFAEB.png)
#### Issues: 無法動態產生新的PV
![](https://i.imgur.com/cKltB86.png)

### Apache Cassandra on premise cloud with OpenEBS

### Apache Cassandra on Azure cloud
![](https://i.imgur.com/zMtmTPt.png)

# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)
* [DataStax](https://www.datastax.com/)
* [CassKop](https://github.com/Orange-OpenSource/casskop)