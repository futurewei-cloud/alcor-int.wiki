## Open Source Items

* E2E deployment pipeline
   - Deployment scripts (ACA/Mizar + kafka + mini controller)
   - Detailed instructions
* Code prepared for open source
  - Code clean up 
  - License statements
  - Code coverage
* Design
  - Key system flows
  - Controller subsystem
  - Control agent subsystem (add architectural diagram)
  - Finalize communication protocol with Alkaid
  - API Design
* Feature design
  - Resource tagging framework

## Post Open-Source Plan

* Controller onboarded to K8S
* Controller services break-down
  - Management services (VPC manager, mac allocator, ip allocator, dns manager etc.)
  - Infrastructure services (node manager, gs programming manager etc.)
  - Cache/Database services
* Integration and Deployment
  - Refactor deployment pipeline + ACA on physical host
  - Update deployment
* Compatibility
  - OVS
* Monitoring
  - Prometheus + Grafana
* Design
  - Key innovation on host agent (compared to Neutron L2/L3 Agents)
  - Multipass control logic
  - Rescue path (more details)
  - Network monitoring (Prometheus + Grafana)