# Weekly work report:
## Data Consistency
###  Apache Cassandra
| 方案一 Cassandra on premise cloud  | 方案二 Cassandra on public cloud (GCP、Azure、AWS) | 方案三 Cassandra on premise cloud and use cloud storage|
| -------- | -------- | -------- |
| 優點: 系統及Storage皆由自己的維運人員管理，可調整性較高，資料皆存於私人資料庫中，對於資料保護較為安全    | 優點: 系統及Storage皆由雲託管，部屬容易，且直接就具有管理頁面可視化管理   | 優點: 管理系統皆在premise cloud可調性也較高     |
| 缺點: 需要部分硬體成本，並且需要實體空間存放機器以及需要花費時間建置    | 缺點: 雲端託管及資料庫儲存空間有用量成本，若未掌控好用量成本負擔較大，資安問題須控管     | 缺點: 雲端資料庫成本需要掌控，若未掌控好用量成本負擔較大，資安問題須控管    |

### Apache Cassandra on premise cloud with local pv & pvc

### Apache Cassandra on premise cloud with OpenEBS

### Apache Cassandra on Azure cloud


# Reference
* [cassandra](https://kubernetes.io/docs/tutorials/stateful-application/cassandra/)
* [DataStax](https://www.datastax.com/)
* [CassKop](https://github.com/Orange-OpenSource/casskop)