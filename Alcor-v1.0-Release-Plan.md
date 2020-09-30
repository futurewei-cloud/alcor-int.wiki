## Open-Source Plan for v1.0 Release
> **Tentative date: 11/30/2020**

> **Release: Alcor v1.0**

> **Release link: TBD**

### New Features Development
* New MicroService design & development
  - Gateway Manager integrated with Prod GW (AI: Liguang/Eric/James)
  - Node Health Monitor (AI: Xiaodong/TBD)
  - New subnet programming path via Subnet Mgr (AI: Kevin/Piaoping/James)
  - Internal DNS Manager (AI: Jianwei)
* Release of New APIs
* Alcor Common Libraries
* Alcor Control Agent Design & Development
  - Design of Elastic IP and SNAT on the host (AI: Eric/James/Liguang) 
  - Design of NACL on the host (AI: Eric/TBD)
  - Implementation of security group (AI: Piaoping)
  - On-demand ovs rule programming for L3 routing (AI: Jianwei)
* MQ Scaling Path Design & Implementation
  - MQ scalability design (AI: Piaoping/Liguang)
  - Implementation of Pulsar DPM client (AI: Min/Piaoping) 
  - Implementation of Pulsar ACA client (AI: Luyao/Piaoping)
* Feature E2E Integration
  - L3 routing on VPC with subnet-level programming (AI:James/Kevin/Xiaodong)
  - Security Group workflow and implementation  (AI: Eric/Kevin/Piaoping)
  - Enable MQ path (AI: Piaoping/Min/Luyao)
* Alcor Client Design to Replace Nova Neutron Client (AI: James/TBD)
  - Support vpc and vpc routing
  - Compatible with Neutron network and Neutron router
  - Implementation

### Alcor Performance & Scalability
* Scalability Design & Improvement 
  - DPM performance tuning (AI: Jianwei/Xiaodong)
  - VPC slicing and on-demand programming (PubSub for remote SG) (AI: Xuwei)
  - VxLan-GPE for remote SG ingress (AI: TBD), pending for remote SG egress (OVS=>GW=>OVS) 
  - Dragonflow and OVN scalability investigation (AI: Eric/Liguang)
* Preliminary performance & scalability comparison with Neutron
  - Focus on 100x throughput (AI:James/Kevin)
  - Scalability test framework of 1M simulated nodes (AI: Wei/Jianwei)
  - gRPC scalability report (AI: Jianwei/Xiaodong)
  - MQ scalability report (AI: Wei/Jianwei)
  - Performance profiling with OpenTracing/Jaeger (AI: James/TBD)
  - ACA performance profiling (AI: Eric/TBD)
  - OVS performance profiling (AI: Xiaodong/Eric)
* Compatibility and Integration with OpenStack

### Alcor Fundamental
* Security
* Fundamental
  - Istio (AI: Kevin)
  - Stretch goal: API spec automation (AI: TBD)
* Deployment, Monitoring and CI/CD
  - Alcor Monitoring with Prometheus and Grafana (AI: Eric/Xiaodong)
  - OpenStack Exporter with Promotheus and Grafana (AI: James)
* Fix bugs

### Integration with Zeta
* Zeta Support from Alcor (AI: Eric/Team)
  - Bucketized research with OVS (AI: Gongming/Mingli)
  - Memory leaking
  - Raising warning level
  - Stretch goal: Zeta plugin on DPM (w/ dependency on Zeta Management APIs)
  - Stretch goal: Host OVS and GW integration (w/ dependency on VxLan-GPE)