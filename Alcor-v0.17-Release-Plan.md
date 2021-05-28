## Open-Source Plan for v0.17 Release
> **Tentative date: 07/30/2021**

> **Release: Alcor v0.17**

> **Release link: TBD**

### Alcor Performance & Scalability
* Scalability Design & Improvement
    - On-demand perf profiling with test controller
    - Data plane perf test using Rally or other tools
* VPC-based implementation for Message Queue scale path 
* Compatibility and Integration with OpenStack
    - Rally test framework enhancement with OSProfiler
    - Containerized ACA to replace Neutron-OpenvSwitch-agent container in kolla-ansible
* Scalability performance test framework for 100K nodes regions and 100K ports VPC

### New Features Development
- New MicroService design & development
    - Network Configuration Manager with GS reconciliation support
    - Data Plane Manager 3.0 to support GS 2.0 and L2/L3 end-to-end
- Alcor Control Agent Design & Development
    - ACA perf profiling for ovsdb channel and ACA/OVS interaction improvement
    - Prototyping a threading-model framework  
    - ACA memory footprint investigation and optimization
- Feature E2E Integration
    - Goal State reconciliation algorithm
       - NCM ground-truth collector
       - NCM to ACA “watch” (continuous query) feature for ACA to learn GS changes and pull it down
    - Routing Rule Update for Neutron Router/Subnet (incl. ACA side)

### Alcor Fundamental
* Alcor DevOps and CI/CD enhancement
    - Support ACA build and deployment in Jenkins pipeline
    - Alcor busybox pingtest fix
* Fix bugs