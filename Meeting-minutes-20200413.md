Weekly work report:
1. API Gateway Requirement
   * Simplify user operations
   * Can be easily managed
   * Low resource usage
   * Support ARM architecture
2. Kong vs Ambassador
   * Kong
     * 擁有龐大的插件生態，能輕易擴展功能
     * Admin管理跟User都在同一介面，藉由不同權限進行管理，簡化複雜度
     * 具備資料庫可以記錄佈署狀態，節點可透過資料庫共享數據進行更新修改
     * 具有成熟的Admin portal，從而能可視化管理Kong 配置
     * Data size 80 MB
   * Ambassador
     * 快速簡易佈署
     * 具備Admin portal，可是化管理配置
     * 無資料庫系統，採用Config-Map來進行狀態紀錄
     * Data size 230 MB

K8S Kong Test:
* Use helm install default image version not support arm, need to change image version
![](https://i.imgur.com/x31e7MB.png)
![](https://i.imgur.com/H0r8rz4.png)

3. kubefed & API gateway topology

kubefed: Used to link all local clusters into one linked group, leave all clusters operated standalone.

API Gateway (kong and other alternatives): translate user-friendly management commands into k8s/federation related commands.

Service requests flow:
(a) Single cluster
(b) Multiple clusters

![](https://i.imgur.com/qR2DIDZ.png)

Reference:
  * [Kong Git Hub](https://github.com/pantsel/konga)
  * [Ambassador Git Hub](https://github.com/datawire/ambassador)