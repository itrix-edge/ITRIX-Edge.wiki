Weekly work report:
1. Kubernetes API Gateway Kong Install
   * Install with helm (change config image version)
      * kong:2.3.0-ubuntu
      * skilledboy/kong-ingress-controller:0.8.0
   * Install with yaml 
   * kong component
      * ingress-kong (kong and kong-ingress-controller)
      * svc kong-proxy 
      * svc kong-validation-webhook
![](https://i.imgur.com/amQV2vc.png)

2. Kubernetes Kong Issues
   * ingress-kong CrashLoopBackOff
      * dial tcp 127.0.0.1:8444: connect: connection refused
![](https://i.imgur.com/nonfdh3.png)


Related Issues:
  * [Kong Admin port does not work](https://github.com/Kong/kong-dist-kubernetes/issues/46)
  * [main.go:144 making HTTP reqeust: Get https://localhost:8444/: dial tcp 127.0.0.1:8444: connect: connection refused](https://github.com/Kong/kubernetes-ingress-controller/issues/568)