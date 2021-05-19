## Open-Source Plan for v0.17 Release
> **Tentative date: 07/30/2021**

> **Release: Alcor v0.17**

> **Release link: TBD**

### New Features Development
* New MicroService design & development
    - Network Configuration Manager with GS reconciliation support
    - Data Plane Manager 3.0 (incl. L2/L3 end-to-end)
* Alcor Control Agent Design & Development
    - ACA perf profiling for ovsdb channel and ACA/OVS interaction improvement
    - Prototyping a threading-model framework  
    - ACA memory footprint investigation and optimization 
* Feature E2E Integration
    - Goal State reconciliation algorithm
         -- NCM ground-truth collector
         -- NCM to ACA “watch” (continuous query) feature for ACA to learn GS changes and pull it down
    - Routing Rule Update for Neutron Router/Subnet (incl. ACA side)

### Alcor Performance & Scalability
* Scalability Design & Improvement
    - On-demand workflow with test controller
    - Data plane perf test using Rally or other tools
* VPC-based implementation for Message Queue scale path 
* Compatibility and Integration with OpenStack
    - Rally test framework enhancement with OSProfiler
    - Containerized ACA to replace Neutron-OpenvSwitch-agent container in kolla-ansible


### Alcor Fundamental
* Alcor DevOps and CI/CD enhancement
    - Support ACA build and deployment in Jenkins pipeline
    - Alcor busybox pingtest fix
* Fix bugs


## Move to 7/30 release 
### New Features Development
* New MicroService design & development
    - Data Plane Manager for GS v2.0
### Alcor Fundamental
* Performance & scalability comparison with Neutron
* Deployment enhancement
    - Enable Horizontal Pod Autoscaler (HPA) for Alcor deployment
    - Enable Cluster Autoscaler (CA) for Alcor deployment
    - Alcor scale out/in performance by K-Bench
    - Alcor inter-services communication performance by K-Bench