## Open-Source Plan for v1.0 Release
> **Tentative date: 11/30/2020**

> **Release: Alcor v1.0**

> **Release link: TBD**

### New Features Development
* New MicroService design & development
  - New subnet programming path via Subnet Mgr (AI: Kevin/Piaoping/James)
  - Gateway Manager integrated with Prod GW (AI: Liguang/Eric/James)
  - Node Health Monitor (AI: Xiaodong/TBD)
* Alcor Control Agent Design & Development
  - Implementation of security group (AI: Eric/Piaoping)
  - Design of Elastic IP and SNAT on the host (AI: Eric/James/Liguang) 
  - Design of NACL on the host (AI: Eric/TBD)
  - On-demand ovs rule programming for L3 routing (AI: Jianwei/Eric)
* MQ Scaling Path Design & Implementation
  - MQ comparison report (AI: Xuwei)
  - MQ scaling path scalability design (AI: Piaoping/Liguang)
  - Implementation of Pulsar DPM client (AI: Min/Piaoping) 
  - Implementation of Pulsar ACA client (AI: Luyao/Piaoping)
* Feature E2E Integration
  - L3 routing on VPC with subnet-level programming (AI:James/Kevin/Xiaodong)
  - Security Group workflow and implementation  (AI: Eric/Kevin/Piaoping)
  - Enable MQ scaling  path (AI: Piaoping/Min/Luyao)
* Alcor Client Design to Replace Nova Neutron Client (AI: James/TBD)
  - Support vpc and vpc routing
  - Compatible with Neutron network and Neutron router
  - Implementation

### Alcor Performance & Scalability
* Scalability Design & Improvement 
  - DPM performance tuning and refactor (AI: Jianwei/Xiaodong/Kevin)
  - VPC slicing and on-demand programming (PubSub for remote SG) (AI: Xuwei)
  - VxLan-GPE for remote SG ingress (AI: Eric/Liguang), pending on remote SG egress 
  - Dragonflow and OVN scalability investigation (AI: Eric/Liguang)
* Preliminary performance & scalability comparison with Neutron
  - Focus on 100x throughput (AI: James/Kevin)
  - Scalability test framework (AI: Wei/Jianwei)
  - gRPC scalability report (AI: Jianwei/Xiaodong)
  - MQ scaling path scalability report (AI: Wei/Jianwei)
  - MQ performance test report (AI: Xuwei)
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

### Integration with Zeta (TBD)
* Zeta Support from Alcor (AI: Eric/Team)
  - Bucketized research with OVS (AI: Gongming/Mingli/Eric)
  - Stretch goal: Zeta plugin on DPM (w/ dependency on Zeta Management APIs)
  - Stretch goal: Host OVS and GW integration (w/ dependency on VxLan-GPE)