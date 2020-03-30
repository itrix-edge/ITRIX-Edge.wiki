weekly work report:
1. Kubernetes over Zero-Tier Network Testing
   * Create container and service `OK`
   * Get service over cluster IP `OK`
   * Use node port to expose service `OK`
   * Get service over master ip with node port `OK`
2. Virtual Network K8S issues
   * Can’t use kubectl exec to connect pod.
   * Reason: Host default route still is really interface not virtual interface. When we use kubectl exec command, that network route path still use the default route. Because this two node can’t use the default route to connection, so the kubectl exec command will fail.
3. Kubernetes over Zero-Tier Network Conclusion
   * Using Zero-Tier network to create Kubernetes cluser has some benefit.
       * Create Kubernetes everywhere
       * Can use Kubernetes API over Zero-Tier network
       * Zero-Tier support massive node
       * Resource management of different regional nodes
   * Using Zero-Tier network to create Kubernetes cluser has some weak point.
       * kubectl exec command can’t use
       * Need to use system resources

Related issue:
   * [Edge Kubernetes Node over Different Vlan Network](https://github.com/itrix-edge/ITRIX-Edge/issues/6)

Reference:
   * [Kubernetes_over_Zero-Tier_network_total_report.md](https://github.com/itrix-edge/ITRIX-Edge/blob/master/docs/Kubernetes_over_Zero-Tier_network_total_report.md)