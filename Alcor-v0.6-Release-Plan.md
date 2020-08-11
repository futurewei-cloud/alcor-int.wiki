## Open-Source Plan for v0.6 Release
> **Tentative date: 08/11/2020**

> **Release: Alcor v0.6**

> **Release link: TBD**

* New MicroService design & development
  - Virtual Mac Manager
  - Subnet Manager
  - Private IP Manager
  - Port Manager
  - Security Group Manager
  - Elastic IP Manager
  - Data Plane Manager
  - Node Metadata Manager
* Release of New APIs
  - Subnet CURD
  - Port CURD and bulk operation
  - Security group and security group rule CURD
  - Port & security group binding/unbinding
  - Segment & segment range CURD
* Alcor Common Libraries
  - Create common modules including AlcorLib, AlcorWeb, and AlcorSchema
  - Improve Ignite database/cache usage
  - Add common async executor to AlcorLib
  - Add common microservice rest clients to AlcorWeb
  - Support service rollback when create/update operation fail
  - Cache layer supports setting of expire time
* Alcor Control Agent Development & Design
  - High-level design of OVS and ACA integration
  - Basic port programming with OVS
  - Design of a two-layer distributed DHCP component and v1 implementation (_AI: Eric/Nan W._)
  - Design and implementation of L3 distributed routing for inter-subnet VM to VM communication
* Preliminary performance comparison with Neutron
* Fundamental
  - Enable Ignite for all microservices
  - Add Code coverage report for Alcor controller repository
  - UT coverage improvement for existing microservices
  - Add Ignite service mock in UTs
  - Standardize service pom and remove unused dependencies
  - Support Swagger API document and Swagger UI
* Compatibility and Integration with OpenStack
  - Integration with Nova
  - Support Authentication with OpenStack Keystone
  - Integration with Horizon UI 
  - Compatible with OpenStack CLI
  - Migration plan for existing Neutron clients 
* Deployment, Monitoring and CI/CD
  - Deploy controller with Kubernetes
  - Enable CI/CD workflow for Alcor controller repository
  - Alcor Monitoring with NetData
* 30+ Bug fixes