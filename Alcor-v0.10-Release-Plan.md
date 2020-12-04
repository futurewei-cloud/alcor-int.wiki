## Open-Source Plan for v0.10 Release
> **Tentative date: 11/30/2020**

> **Release: Alcor v0.10**

> **Release link: TBD**

### New Features Development
* New MicroService design & development
  - New subnet programming path via Subnet Mgr (AI: Kevin/Piaoping/James)
  - Node Health Monitor (AI: Xiaodong/TBD)
* Alcor Control Agent Design & Development
  - Implementation of security group (AI: Eric/Piaoping)
  - Design of Elastic IP and SNAT on the host (AI: Eric/James/Liguang) 
  - Design of NACL on the host (AI: Eric/TBD)
  - On-demand ovs rule programming for L3 routing (AI: Jianwei/Eric)
  - Port & Neighbor deletion support on host (AI: Eric)
* MQ Scaling Path Design & Implementation
  - MQ performance comparison report (AI: Xuwei)
  - MQ scaling path scalability design (AI: Piaoping/Liguang)
  - Implementation of Pulsar DPM client (AI: Min/Piaoping) 
  - Implementation of Pulsar ACA client (AI: Luyao/Piaoping)
  - Enable MQ scaling  path (AI: Piaoping/Min/Luyao)
* Feature E2E Integration
  - L3 routing on VPC with subnet-level programming (AI:James/Kevin/Xiaodong)
  - Security Group workflow and implementation  (AI: Eric/Kevin/Piaoping)
* Alcor Client Design to Replace Nova Neutron Client (AI: James/TBD)
  - Support vpc and vpc routing
  - Compatible with Neutron network and Neutron router
  - Implementation

### Alcor Performance & Scalability
* Scalability Design & Improvement 
  - DPM performance tuning and refactor (AI: Jianwei/Xiaodong/Kevin)
  - VPC slicing and on-demand programming (PubSub for remote SG) (AI: Xuwei/Liguang)
  - VxLan-GPE for remote SG ingress (AI: Eric/Liguang), pending on remote SG egress 
  - Dragonflow and OVN scalability investigation (AI: Eric/Liguang)
* Preliminary performance & scalability comparison with Neutron
  - Focus on 100x throughput (AI: James/Kevin)
  - Scalability test framework (AI: Wei/Jianwei)
  - gRPC scalability report (AI: Jianwei/Xiaodong)
  - MQ scaling path scalability report (AI: Wei/Jianwei)
  - ACA performance profiling (AI: Eric/TBD)
  - OVS performance profiling (AI: Xiaodong/Eric)
  - Port Manager performance profiling (AI: Piaoping)
  - Mac Manager performance profiling (AI: Jianwei)
  - Performance profiling with OpenTracing/Jaeger (AI: James/TBD)
* Compatibility and Integration with OpenStack

### Alcor Fundamental
* Security
  - RBAC support for new customer-facing APIs (AI: Kevin/James)
* Fundamental
  - Istio (AI: Kevin)
* Deployment, Monitoring and CI/CD
  - Alcor Monitoring with Prometheus and Grafana (AI: Eric/Xiaodong)
  - Stretch goal： OpenStack Exporter with Promotheus and Grafana (AI: James)
* Fix bugs

### Integration with Zeta
* Zeta Support from Alcor (AI: Eric/Team)
  - High-level design on Alcor & Zeta integration (AI: Eric/James)
  - Basic framework of Zeta support implemented in ACA （AI: Eric/Mingli) including Host OVS and GW integration
  - ACA & Zeta test setup (in progress)
  - Bucketized research with OVS and basic implementation (AI: Gongming/Mingli/Eric)