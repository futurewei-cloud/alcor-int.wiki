## Open-Source Plan for v1.0 Release
> **Tentative date: 11/30/2020**

> **Release: Alcor v1.0**

> **Release link: TBD**

* New MicroService design & development
  - Gateway Manager (integrated with Prod GW), AI: Liguang/Eric/James
  - Node Health Monitor (stretch goal), AI: Xiaodong/TBD
* Release of New APIs
* Alcor Common Libraries
* Alcor Control Agent Design & Development - _Eric/James/Liguang_
  - Design of Elastic IP and SNAT on the host
  - Design of NACL on the host
  - Implementation of security group
* Alcor Client Design to Replace Nova Neutron Client - _James_
  - Support vpc and vpc routing
  - Compatible with Neutron network and Neutron router
  - Implementation
* Scalability Design 
  - Dragonflow and OVN scalability investigation
  - gRPC scalability report 
  - MQ scalability design and implementation
  - VPC slicing and on-demand programming (PubSub for remote SG)
  - VxLan-GPE for remote SG ingress
  - Remote SG egress (OVS=>GW=>OVS)
* E2E Integration
  - L3 routing on VPC with subnet-level programming (AI:James/Kevin/Xiaodong)
  - Security Group workflow and implementation  (AI: Eric/Kevin/Piaoping)
* Preliminary performance comparison with Neutron
  - Focus on 100x throughput (AI:James/Kevin)
  - Scalability test framework of 1M simulated nodes (AI:Wei/Jianwei)
  - Performance profiling with OpenTracing/Jaeger (AI:James/TBD)
  - ACA performance profiling (AI:Eric/TBD)
  - OVS performance profiling (AI:Xiaodong/Eric)
* Compatibility and Integration with OpenStack
* Zeta Support from Alcor (AI: Eric/Team)
  - Bucketized research with OVS
  - Memory leaking
  - Raising warning level
  - Stretch goal: Zeta plugin on DPM (w/ dependency on Zeta Management APIs)
  - Stretch goal: Host OVS and GW integration (w/ dependency on VxLan-GPE)
* Security
* Fundamental
  - Istio (AI: Kevin)
  - API spec automation (stretch goal)
* Deployment, Monitoring and CI/CD
  - Alcor Monitoring with Prometheus and Grafana (AI: TBD)
  - OpenStack Exporter with Promotheus and Grafana (AI: TBD)
* Fix bugs