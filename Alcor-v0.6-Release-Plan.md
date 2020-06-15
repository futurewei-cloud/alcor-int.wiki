## Open-Source Plan for v0.6 Release
> **Tentative date: 06/30/2020**

> **Release: Alcor v0.6**

> **Release link: TBD**

* New MicroService design & development
  - Virtual Mac Manager
  - Subnet Manager
  - Private IP Manager
  - Port Manager
  - Security Group Manager
  - Elastic IP Manager (pending)
  - Data Plane Manager (pending)
  - Node Metadata Manager
* Release of New APIs
  - Subnet CURD
  - Port CURD and bulk operation
  - Security group and security group rule CURD
  - Port & security group binding/unbinding
  - Segment & segment range CURD
  - IP availability & usage stat (pending)
* Alcor Common Libraries
  - Create common modules including AlcorLib, AlcorWeb, and AlcorSchema
  - Improve Ignite database/cache usage
  - Add common async executor to AlcorLib
  - Add common microservice rest clients to AlcorWeb
  - Support service rollback when create/update operation fail
  - Cache layer supports setting of expire time
* Alcor Control Agent Development & Design
  - High-level design of OVA and ACA integration
  - Basic port programming with OVS (pending)
  - Design and implementation of a two-layer distributed DHCP component (pending)
  - Design and implementation of L3 distributed routing (pending)
* Fundamental
  - Enable Ignite for all microservices
  - Add Code coverage report for Alcor controller repository
  - UT coverage improvement for existing microservices
  - Add Ignite service mock in UTs
  - Standardize service pom and remove unused dependencies
  - Support Swagger API document and Swagger UI
  - Preliminary performance comparison with Neutron (pending)
* Compatibility and Integration with OpenStack
  - Integration with Nova (pending)
  - Support Authentication with OpenStack Keystone
  - Migration plan for existing Neutron clients 
* Deployment and CI/CD
  - Deploy controller with Kubernetes and Helm (pending)
  - Enable CI/CD workflow for Alcor controller repository