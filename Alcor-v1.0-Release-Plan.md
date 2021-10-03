## Open-Source Plan for v1.0 Release
> **Tentative date: 12/30/2021**

> **Release: Alcor v1.0**

> **Release link: TBD**

### New Features Development 
- [ ] Feature E2E Integration
   - [ ] Data Plane Manager v3.0
        - [ ] Support GS 2.0
        - [ ] Support L2/L3 end-to-end
        - [ ] Support L3 routing rule update end-to-end
   - [ ] ACA to support GS 2.0 for routing rule update
   - [ ] Subnet Manager v2.0 for higher concurrency and throughput
   - [ ] Route Manager v2.0 for higher concurrency and throughput
   - [ ] UT enhancement for routing rule update in ACA and DPM
- [ ] Cloud Messaging Service Design
   - [X] High-level requirement and challenges
   - [ ] Client-to-service communication pattern
   - [X] Service API
   - [ ] Partitioned and cache service
   - [ ] In-service messaging
   - [ ] Service-to-host communication pattern
   - [ ] Goal state communication
   - [ ] Light-weighted agent
   - [ ] Distributed tracing and monitoring
   - [ ] Goal State reconciliation algorithm
       - [ ] NCM ground-truth collector design
       - [ ] NCM to ACA “watch” (continuous query) feature for ACA to learn GS changes and pull it down
       - [ ] Network Configuration Manager with GS reconciliation support (stretch goal)
   - [ ] Performance investigation for new Ignite feature watch list
- [ ] [Host network configuration optimization](https://github.com/tianyuan129/alcor-control-agent/blob/master/docs/on_demand_cache.adoc) 
   - [ ] Topic I: Topology-aware policy based route reachability detection and lookup
       - [X] Phase I: fundamental lookup data structure of consolidated reachability-adjusted routes
       - [ ] Phase II: (enhancement) lookup path trimming and optimization (stretch goal)
   - [ ] Topic II: Multi types input policy conflict detection and routes optimization (stretch goal)
- [ ] Alcor Consolidated APIs
   - [ ] Investigate Nova-Neutron APIs workflow
   - [ ] Design new Alcor APIs to simplify VM boot process
   - [ ] Write python Nova Alcor client to utilize new APIs

### Alcor Performance & Scalability
* Run Alcor performance test via Rally
    - [X] [v0.17 perf test plan](https://github.com/futurewei-cloud/alcor/pull/643)
    - [ ] Routing rule update new scenario E2E
    - [ ] [Consolidate Rally test script to run all test at once](https://github.com/futurewei-cloud/alcor-perf/pull/6)
    - [ ] Fix existing Rally test cases and Alcor bugs
        - [ ] Router-related resource cleanup issue
       - [ ] [Separate Neutron and VPC router scenarios for getSubnetRouteTable](https://github.com/futurewei-cloud/alcor/issues/647) 
       - [ ] [Issue 666: Ip address allocation not found, 404 error by IP manager](https://github.com/futurewei-cloud/alcor/issues/666) (__Under Test__)
       - [ ] [Issue 667: 412 Precondition Failed Ip address conflict with exist](https://github.com/futurewei-cloud/alcor/issues/667) (__Under Test__)
* On-demand perf profiling with test controller
    - [ ] Throughput measurement on on-demand E2E
    - [ ] On-demand test automation script (stretch goal)
    - [ ] Ignite R/W optimization
       - [ ] NCM to Ignite profiling and latency data collection for both goal state provisioning and on-demand requests
       - [X] [NCM cache write optimization](https://github.com/futurewei-cloud/alcor/pull/659)
       - [ ] Batch cache write
    - [ ] [Fix ACA crash issue when concurrently processing a large number of GoalStates](https://github.com/futurewei-cloud/alcor-control-agent/issues/248)
* [Alcor Control Agent major refactor for ultimate performance](https://github.com/futurewei-cloud/alcor/issues/639)
    - [ ] ACA perf profiling for aca/ovs interaction improvement
       - [X] perf profiling for new channel mechanism of ovs connection/flows
       - [ ] perf profiling for new channel mechanism of ovsdb connection/records
    - [X] Flow table installation latency improvement
    - [ ] [Driver communication layer that exchanges commands and events with ovs and ovsdb](https://github.com/futurewei-cloud/alcor-control-agent/issues/252)
       - [X] lib-fluid library (for connection control) importing and wrapper migration
       - [X] openvswitch library (for flow control) importing and wrapper migration 
       - [X] integration with existing ovs control based on vconn
       - [X] support of normal flow operations (add/mod/del etc.)
       - [ ] support of advanced feature of bundling (requires OF1.4 and above)
    - [ ] Coding style alignment across ACA codes
    - [ ] [State computation/orchestration layer](https://github.com/futurewei-cloud/alcor-control-agent/issues/251) (stretch goal)
       - [ ] evaluation of cpp logic agnostic high performance framework
       - [ ] migration of existing goal-state to flow manipulation to new mechanism
    - [ ] ACA threading model to support high-concurrency
    - [ ] ACA memory footprint investigation and optimization

### Alcor Fundamental
* [OpenStack Cross-Service Request-Level Profiling](https://github.com/futurewei-cloud/alcor/issues/631)
    - [ ] Environment Setup
    - [ ] [Use Jaeger's openstracing features in Alcor](https://github.com/futurewei-cloud/alcor/issues/633)
    - [ ] Tool and script development
        - [ ] OSProfiler to Jaeger trace convertor
* Alcor Monitoring by Prometheus and Grafana
    - [ ] Metrics collector for K8s services, container, and bare metal 
    - [ ] Set up Prometheus and Grafana
* Alcor DevOps and CI/CD enhancement
    - [ ] [Support ACA build and deployment in Jenkins pipeline](https://github.com/futurewei-cloud/alcor/issues/615)
* Alcor autoscaling support
    - [ ] [Enable Horizontal Pod Autoscaler (HPA) for Alcor deployment](https://github.com/futurewei-cloud/alcor/issues/635) (__Under Testing!__)
    - [ ] [Enable Cluster Autoscaler (CA) for Alcor deployment](https://github.com/futurewei-cloud/alcor/issues/636)
* Fix bugs
    - [X] [VPC mgr: /segments/createDefaultTable API creating default segment table for network takes too long](https://github.com/futurewei-cloud/alcor/issues/626)

### University Collaboration (stretch goal)
* VPC-based implementation for Message Queue scale path (Min Chen/Luyao) - ETA 8/15 e2e func, start perf testing
* Scalability test framework for 1M nodes regions and 100K ports VPC (Jiawei/Min Chen) - ETA 8/30
* ML-based on-demand programming (Yan Yu/Shuang Liang) - Req. cleared, ETA 8/4 for related works

### Nice to have 
* [Rest Documents](https://github.com/futurewei-cloud/alcor/pull/177) 
- [ ] [Host network configuration optimization](https://github.com/tianyuan129/alcor-control-agent/blob/master/docs/on_demand_cache.adoc) 
   - [ ] Topic I: Rule optimizer for fast lookup
   - [ ] Topic II: Topology-aware state reconciliation (stretch goal)
   - [ ] Topic III: Multi-service rule conflict detection and resolution (stretch goal)