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
#### Submit DDL and DML commands to the connected Cassandra database
With the connection to Cassandra's cqlsh established inside the Kubernetes cluster, we can submit DDL and DML commands.
Example: 
```shell=
CREATE KEYSPACE IF NOT EXISTS cycling WITH replication = { 'class' : 'NetworkTopologyStrategy', 'dc1' : '3' };

Define a table. Example:
CREATE TABLE IF NOT EXISTS cycling.cyclist_semi_pro (
   id int, 
   firstname text, 
   lastname text, 
   age int, 
   affiliation text,
   country text,
   registration date,
   PRIMARY KEY (id));

Load some data. Example:
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (1, 'Carlos', 'Perotti', 22, 'Recco Club', 'ITA', '2020-01-12');
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (2, 'Giovani', 'Pasi', 19, 'Venezia Velocità', 'ITA', '2016-05-15'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (3, 'Frances', 'Giardello', 24, 'Menaggio Campioni', 'ITA', '2018-07-29'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (4, 'Mark', 'Pastore', 19, 'Portofino Ciclisti', 'ITA', '2017-06-16'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (5, 'Irene', 'Cantona', 24, 'Como Velocità', 'ITA', '2012-07-22'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (6, 'Hugo', 'Herrera', 23, 'Bellagio Ciclisti', 'ITA', '2004-02-12');
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (7, 'Marcel', 'Silva', 21, 'Paris Cyclistes', 'FRA', '2018-04-28'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (8, 'Theo', 'Bernat', 19, 'Nice Cavaliers', 'FRA', '2007-05-15'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (9, 'Richie', 'Draxler', 24, 'Normandy Club', 'FRA', '2011-02-26'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (10, 'Agnes', 'Cavani', 22, 'Chamonix Hauteurs', 'FRA', '2020-01-02'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (11, 'Pablo', 'Verratti', 19, 'Chamonix Hauteurs', 'FRA', '2006-05-15'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (12, 'Charles', 'Eppinger', 24, 'Chamonix Hauteurs', 'FRA', '2018-07-29'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (13, 'Stanley', 'Trout', 30, 'Bolder Boulder', 'USA', '2016-02-12'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (14, 'Juan', 'Perez', 31, 'Rutgers Alumni Riders', 'USA', '2017-06-16'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (15, 'Thomas', 'Fulton', 27, 'Exeter Academy', 'USA', '2012-12-15'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (16, 'Jenny', 'Hamler', 28, 'CU Alums Crankworkz', 'USA', '2012-07-22'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (17, 'Alice', 'McCaffrey', 26, 'Pennan Power', 'GBR', '2020-02-12'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (18, 'Nicholas', 'Burrow', 26, 'Aberdeen Association', 'GBR', '2016-02-12'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (19, 'Tyler', 'Higgins', 24, 'Highclere Agents', 'GBR', '2019-07-31'); 
INSERT INTO cycling.cyclist_semi_pro (id, firstname, lastname, age, affiliation, country, registration) VALUES (20, 'Leslie', 'Boyd', 18, 'London Cyclists', 'GBR', '2012-12-15'); 

Run a query. Example:
SELECT * FROM cycling.cyclist_semi_pro;
```

### Wrong Use Cases For Cassandra
If you have a database where you depend on any of the following things– Cassandra is wrong for your use case. Please don’t even consider Cassandra. You will be unhappy.
* Tables have multiple access paths. Example: lots of secondary indexes.
* The application depends on identifying rows with sequential values. MySQL autoincrement or Oracle sequences.
* Cassandra does not do ACID. LSD, Sulphuric or any other kind. If you think you need it go elsewhere. Many times people think they do need it when they don’t.
* Aggregates: Cassandra does not support aggregates, if you need to do a lot of them, think another database.
* Joins: You many be able to data model yourself out of this one, but take care.
* Locks: Honestly, Cassandra does not support locking. There is a good reason for this. Don’t try to implement them yourself. I have seen the end result of people trying to do locks using Cassandra and the results were not pretty.
* Updates: Cassandra is very good at writes, okay with reads. Updates and deletes are implemented as special cases of writes and that has consequences that are not immediately obvious.
* Transactions: CQL has no begin/commit transaction syntax. If you think you need it then Cassandra is a poor choice for you. Don’t try to simulate it. The results won’t be pretty.

### When You Should Think About Using Cassandra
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