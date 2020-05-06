Weekly work report:
1. Kong api testing
   * Verification function ---> OK
   ![](https://i.imgur.com/CQL1eke.png)
   * Create application test ---> OK 
       * Create [webshell-all-in-one.yaml](https://github.com/introclass/kubernetes-yamls/blob/master/all-in-one/webshell-all-in-one.yaml)
       ![](https://i.imgur.com/PN4ZOiN.png)
       * Get All Service
       ![](https://i.imgur.com/74mMvpv.png)
       * Access webshell via kong-proxy service
       ![](https://i.imgur.com/zq9rb9B.png) 
2. Kong GUI
   * Konga
      * Multi-user management
      * Manage multiple Kong nodes
      * Manage all Kong Admin API
      * Use snapshot to backup, restore and migrate Kong nodes
      * Use health check to monitor node and API status
   ![](https://i.imgur.com/TVjjquo.png)
   * kong-dashboard
   ![](https://i.imgur.com/o5V4Fyq.png)
3. Project Change:
   * Add CNI tool install step in the project [pre-setup](https://github.com/itrix-edge/pre-setup).
4. Design Change:
   * Confirm appliance internet connectivity: MetalLB L2/BGP IP request -> k8s network-operator -> (telnet or API or TR069) -> Vigor 2133 Router (No GBP).

Data File:
  * [kong-ingress-controller](https://hub.docker.com/r/davidkan1993/itri-kong-ingress/tags)
  * [kong:2.0.1-ubuntu](https://hub.docker.com/_/kong?tab=tags)
  * [kong yaml](https://bit.ly/kong-ingress-dbless)



Reference:
  * [Kong學習筆記](https://www.lijiaocn.com/%E9%A1%B9%E7%9B%AE/2018/09/30/integrate-kubernetes-with-kong.html) 