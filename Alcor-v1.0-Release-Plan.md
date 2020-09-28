## Open-Source Plan for v1.0 Release
> **Tentative date: 11/30/2020**

> **Release: Alcor v1.0**

> **Release link: TBD**

* New MicroService design & development
  - Gateway Manager (integrated with Prod GW)
  - Node Health Monitor (stretch goal)

* Release of New APIs
  
* Alcor Common Libraries
  

* Alcor Control Agent Design & Development
  - Discussion of SG on GW
  - Design of Elastic IP and SNAT on the host
  - Design of NACL on the host

* Alcor Client Design to Replace Nova Neutron Client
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
  - L3 routing on VPC (with subnet-level programming)
  - Security Group workflow and implementation
  
* Preliminary performance comparison with Neutron
  - Focus on 100x throughput
  - Scalability test framework of 1M simulated nodes
  - Performance profiling with OpenTracing/Jaeger
  - ACA performance profiling

* Compatibility and Integration with OpenStack

* Zeta Support from Alcor
  - Bucketized research with OVS
  - Memory leaking
  - Raising warning level
  - Stretch goal: Zeta plugin on DPM (w/ dependency on Zeta Management APIs)
  - Stretch goal: Host OVS and GW integration (w/ dependency on VxLan-GPE)

* Security

* Fundamental

* Deployment, Monitoring and CI/CD

* Fix bugs