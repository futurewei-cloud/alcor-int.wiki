# Monitoring with Netdata

Netdata (https://www.netdata.cloud/) is a very good tool to monitor physical machines, VMs and containers. It has a nice integration with k8s (https://github.com/netdata/helmchart). This wiki page illustrate its capabilities:

Installation instruction is available at the bottom of the wiki page: https://github.com/futurewei-cloud/alcor-int/wiki/K8s-Cluster-Setup-Guide-with-Mizar-MP

Netdata master only collects data from Netdata slaves running on all k8s nodes including k8s master node:
![](https://github.com/futurewei-cloud/alcor-int/alcor-int/blob/master/monitoring/netdata/1.netdata_master.JPG)

Click on the upper left to go to one of the k8s node:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/monitoring/netdata/2.netdata_goto_node.JPG)

It gives an overview the k8s node status:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/Monitoring/netdata/3.netdata_node_overview.JPG)

Click on Applications on the left sidebar then select AlcorController:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/Monitoring/netdata/4.netdata_AlcorController.JPG)

Click on Applications on the left sidebar then select AlcorControlAgent:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/Monitoring/netdata/5.netdata_AlcorControlAgent.JPG)

Click on kubelet on the left sidebar:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/Monitoring/netdata/6.netdata_kubelet.JPG)

Click on a container on the left sidebar:
![](https://github.com/futurewei-cloud/alcor-int/blob/master/Monitoring/netdata/7.netdata_container.JPG)
