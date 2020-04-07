Weekly work report:
1. Create a kubernetes cluster on arm platform
   * kubernetes version v1.13.10
   * Install helm v2 to check kubefed install
2. Kubernetes API gateway survey
   * Kong
      * 擁有龐大的插件生態，能輕易擴展Kong 支持的功能，比如API 認證，流控，訪問限制等
      * Kong 服務本身和Admin 管理API 都集成在一個進程，通過端口區分兩者，簡化了部署的複雜度
      * Kong 節點的配置統一持久化到數據庫，所有節點通過數據庫共享數據，在Ingress 更新後能實時同步到各個節點
      * Kong 有成熟的第三方管理UI 和Admin 管理API 對接，從而能可視化管理Kong 配置
   * Ambassador
      * Ambassador 是由 Datawire 開源的一個 API 閘道器，主要在 Kubernetes 容器編排框架中使用
      * Envoy 是一個處理邊緣入口和內部服務之間網路通訊的 L7 代理和通訊匯流排 
      * Ambassador 本質上是一個通過配置邊緣 /API 來管理 Envoy 代理資料面板的控制面板

K8S Ambassador Test:
  * Already running on test cluster 
![](https://i.imgur.com/PUaFKgh.png)
![](https://i.imgur.com/UBQAtCi.png)

Reference:
  * [Kong Git Hub](https://github.com/pantsel/konga)
  * [Ambassador Git Hub](https://github.com/datawire/ambassador)
