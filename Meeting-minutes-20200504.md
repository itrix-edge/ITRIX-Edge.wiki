Weekly work report:
1. Kong Dashboard Testing
   * Konga
      * Multi-user management
      * Manage multiple Kong nodes
      * Manage all Kong Admin API
      * Use snapshot to backup, restore and migrate Kong nodes
      * Use health check to monitor node and API status
   * kong-dashboard
      * ingress-kong (kong and kong-ingress-controller)
      * svc kong-proxy 
      * svc kong-validation-webhook
   * Run successfully
![](https://i.imgur.com/dN4rFUz.png)

2. Kubernetes Kong Issues
   * ingress-kong CrashLoopBackOff
      * dial tcp 127.0.0.1:8444: connect: connection refused
   * The reason is because the kong and kong-ingress-controller versions cannot match.
   * kong:2.0.1-ubuntu and kong-ingress-controller:0.8.0 can run on arm architecture.


Related Issues:
  * [Kong Admin port does not work](https://github.com/Kong/kong-dist-kubernetes/issues/46)
  * [main.go:144 making HTTP reqeust: Get https://localhost:8444/: dial tcp 127.0.0.1:8444: connect: connection refused](https://github.com/Kong/kubernetes-ingress-controller/issues/568)