# Monitoring with Netdata

Netdata (https://www.netdata.cloud/) is a very good tool to monitor physical machines, VMs and containers. It has a nice integration with k8s (https://github.com/netdata/helmchart). This wiki page illustrate the that capability:

Installation instruction is at the bottom of this wiki page: https://github.com/futurewei-cloud/mizar-mp/wiki/K8s-Cluster-Setup-Guide-with-Mizar-MP

Netdata master only collects data from Netdata slaves running on all k8s nodes including master:
![](https://github.com/futurewei-cloud/mizar-mp/blob/970881963a4a1d560dc4a040c9315cbdd5f0ce87/Monitoring/netdata/1.netdata_master.JPG)

Click on the upper left to go to one of the k8s node:
![](https://github.com/futurewei-cloud/mizar-mp/blob/970881963a4a1d560dc4a040c9315cbdd5f0ce87/Monitoring/netdata/2.netdata_goto_node.JPG)

It will give an an overview the k8s node status:
![](https://github.com/futurewei-cloud/mizar-mp/blob/970881963a4a1d560dc4a040c9315cbdd5f0ce87/Monitoring/netdata/3.netdata_node_overview.JPG)

Click on kubelet on the left sidebar to see matrix from kubelet:
![](https://github.com/futurewei-cloud/mizar-mp/blob/970881963a4a1d560dc4a040c9315cbdd5f0ce87/Monitoring/netdata/4.netdata_node_kubelet.JPG)

Click on a container on the left sidebar to see detail data about it:
![](https://github.com/futurewei-cloud/mizar-mp/blob/970881963a4a1d560dc4a040c9315cbdd5f0ce87/Monitoring/netdata/5.netdata_node_container.JPG)
