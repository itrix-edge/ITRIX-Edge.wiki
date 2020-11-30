# Weekly work report:
## Data Consistency
###  Apache Cassandra on GCP
#### Single DC Setup

![](https://i.imgur.com/8ykrTKZ.png)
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
```

#### Wrong Use Cases For Cassandra
If you have a database where you depend on any of the following things– Cassandra is wrong for your use case. Please don’t even consider Cassandra. You will be unhappy.
* Tables have multiple access paths. Example: lots of secondary indexes.
* The application depends on identifying rows with sequential values. MySQL autoincrement or Oracle sequences.
* Cassandra does not do ACID. LSD, Sulphuric or any other kind. If you think you need it go elsewhere. Many times people think they do need it when they don’t.
* Aggregates: Cassandra does not support aggregates, if you need to do a lot of them, think another database.
* Joins: You many be able to data model yourself out of this one, but take care.
* Locks: Honestly, Cassandra does not support locking. There is a good reason for this. Don’t try to implement them yourself. I have seen the end result of people trying to do locks using Cassandra and the results were not pretty.
* Updates: Cassandra is very good at writes, okay with reads. Updates and deletes are implemented as special cases of writes and that has consequences that are not immediately obvious.
* Transactions: CQL has no begin/commit transaction syntax. If you think you need it then Cassandra is a poor choice for you. Don’t try to simulate it. The results won’t be pretty.

#### When You Should Think About Using Cassandra
Every database server ever designed was built to meet specific design criteria. Those design criteria define the use cases where the database will fit well and the use cases where it will not.

Cassandra’s design criteria are the following:
* Distributed: Runs on more than one server node.
* Scale linearly: By adding nodes, not more hardware on existing nodes.
* Work globally: A cluster may be geographically distributed.
* Favor writes over reads: Writes are an order of magnitude faster than reads.
* Democratic peer to peer architecture: No master/slave.
* Favor partition tolerance and availability over consistency: Eventually consistent.
* Support fast targeted reads by primary key: Focus on primary key reads alternative paths are very sub-optimal.
* Support data with a defined lifetime: All data in a Cassandra database has a defined lifetime no need to delete it after the lifetime expires the data goes away.

# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)
* [DataStax](https://www.datastax.com/)
* [CassKop](https://github.com/Orange-OpenSource/casskop)