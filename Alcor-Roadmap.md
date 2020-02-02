## Release 0.1 for Mizar-MP Open Source 
> **Target date: 01/31/2020**

> **Release: 0.1** 

> **Release link: https://github.com/futurewei-cloud/mizar-mp**

* E2E deployment pipeline
   - Deployment scripts (ACA/Mizar + kafka + mini controller)
   - Detailed instructions
* Controller onboarded to K8S
* Code prepared for open source
  - Code clean up 
  - License statements
  - Code coverage
* Architecture design
  - Control agent subsystem (add architectural diagram)
  - Finalize communication protocol with Alkaid
  - API Design
* Monitoring
  - NetData

## Open-Source Plan for Alcor 1.0
> **Tentative date: 12/31/2020**

> **Release: 1.0**

> **Release link: TBD**
 

* Controller services break-down
  - Management services (VPC manager, mac allocator, ip allocator, dns manager etc.)
  - Infrastructure services (node manager, gs programming manager etc.)
  - Cache/Database services
* Controller onboarded to Istio/Envoy
* Integration and Deployment
  - Refactor deployment pipeline + ACA on physical host
  - Update deployment
  - Controller grey release
* Compatibility
  - OVS support 
  - CNI plugin for Alcor
  - OpenStack plugin
* Architecture design
  - Key innovation on host agent (compared to Neutron L2/L3 Agents)
  - Multipass control logic
  - Rescue path (more details)
  - Network monitoring (Prometheus + Grafana)
* Feature design & development
  - Resource tagging framework 
  - Deletion of VPC/Subnet/Endpoints
  - Security group
  - ACL
  - Routing table
  - QoS
  - Load balancer
  - IP Tagging
  - Service Tagging
  - Dual stack for IPv4/v6
* Monitoring
  - NetData + Prometheus + Grafana
