## Open-Source Plan for v0.18 Release
> **Tentative date: 08/30/2021**

> **Release: Alcor v0.18**

> **Release link: TBD**

### Alcor Performance & Scalability
* [OpenStack Cross-Service Request-Level Profiling](https://github.com/futurewei-cloud/alcor/issues/631)
    - [ ] Environment Setup
        - [x] Set up OpenStack cluster with kolla-ansible, and enable OSProfiler and Rally
        - [x] Set up Alcor Controller service with K8s
        - [X] [Set up ElasticSearch search and analytics cluster in Alcor's k8s deployment](https://github.com/futurewei-cloud/alcor/issues/628)
        - [X] [Set up SIG storage local cluster]()
        - [X] Upgrade Rally version in Medina perf test cluster
        - [X] Upgrade OSProfiler version in Medina perf test cluster (Nova, KeyStone, Cinder, Glance)
        - [X] Install Jaeger in Medina perf test cluster
    - [ ] [Use Jaeger's openstracing features in Alcor](https://github.com/futurewei-cloud/alcor/issues/633)
        - [X] [Service level tracing support](https://github.com/futurewei-cloud/alcor/pull/651)
        - [X] Function level tracing support
        - [X] Pass trace from PM to DPM (__Completed__)
    - [ ] Tool and script development
        - [x] [Containerized ACA to replace Neutron-OpenvSwitch-agent container in kolla-ansible](https://github.com/futurewei-cloud/alcor/issues/630)
        - [X] [Enable OSProfiler for Nova neutron client](https://github.com/futurewei-cloud/alcor/issues/632) (__Completed__)
        - [ ] OSProfiler to Jaeger trace convertor
* Run Alcor performance test via Rally
    - [X] [v0.17 perf test plan](https://github.com/futurewei-cloud/alcor/pull/643)
    - [ ] Routing rule update new scenario E2E
       - [X] [Write new Rally plugin and test configuration for routing rule update](https://github.com/futurewei-cloud/rally-openstack-alcor/pull/1) (__Completed__)
       - [X] [Customize Python Neutron client to support update/delete subnet route table](https://github.com/futurewei-cloud/python-alcorclient/pull/1) (__Completed__)
       - [ ] Run new Rally test create-and-list-routers for L3 testing
    - [ ] [Consolidate Rally test script to run all test at once](https://github.com/futurewei-cloud/alcor-perf/pull/6)
    - [ ] Fix existing Rally test cases and Alcor bugs
        - [ ] Router-related resource cleanup issue
       - [X] [Issue 646: Add a flag to getOrCreateVpcRouter to allow customize router creation](https://github.com/futurewei-cloud/alcor/issues/646)
       - [ ] [Separate Neutron and VPC router scenarios for getSubnetRouteTable](https://github.com/futurewei-cloud/alcor/issues/647) 
       - [X] [Issue 648: Allow to delete subnet w/o a gateway port](https://github.com/futurewei-cloud/alcor/issues/648)
       - [X] [Issue 654: Separate RM getOrCreateSubnetRouteTable into two APIs and consolidate POST with createNeutronSubnetRouteTable](https://github.com/futurewei-cloud/alcor/issues/647)
       - [X] [Issue 656: Routing entry concurrent insertion can't be handled by RM](https://github.com/futurewei-cloud/alcor/issues/656) (fixed in [PR 658](https://github.com/futurewei-cloud/alcor/pull/658))
       - [X] [PR 661: Fix gateway port duplicated creation issue](https://github.com/futurewei-cloud/alcor/pull/661)
       - [X] [Issue 662: Fix race condition in subnet deletion API](https://github.com/futurewei-cloud/alcor/issues/662) (fixed in [PR 663]( https://github.com/futurewei-cloud/alcor/pull/663))
       - [ ] [Issue 666: Ip address allocation not found, 404 error by IP manager](https://github.com/futurewei-cloud/alcor/issues/666) (__Under Test__)
       - [ ] [Issue 667: 412 Precondition Failed Ip address conflict with exist](https://github.com/futurewei-cloud/alcor/issues/667) (__Under Test__)
       - [X] [Issue 668: Fix handling of failed compute node in DPM](https://github.com/futurewei-cloud/alcor/issues/668)
       - [X] [Regression Fix: Allow empty routing table when creating router state](https://github.com/futurewei-cloud/alcor/pull/671)
* On-demand perf profiling with test controller
    - [X] Latency measurement on on-demand E2E
    - [ ] On-demand test automation script (stretch goal)
    - [ ] Ignite R/W optimization
       - [ ] NCM to Ignite profiling and latency data collection for both goal state provisioning and on-demand requests
       - [X] [NCM cache write optimization](https://github.com/futurewei-cloud/alcor/pull/659)
       - [ ] Batch cache write
    - [X] [NCM-ACA communication channel optimization](https://github.com/futurewei-cloud/alcor/issues/638)
       - [X] On-demand Query Channel optimization
         - [X] [ACA async gRPC client for unblocking on-demand calls](https://github.com/futurewei-cloud/alcor-control-agent/pull/241)
         - [X] [ACA intelligent thread sleep for pushed GS](https://github.com/futurewei-cloud/alcor-control-agent/pull/241)
       - [ ] GoalState Push Channel optimization
         - [X] [NCM gRPC client: gRPC channel/stub pool and keepalive for channels](https://github.com/futurewei-cloud/alcor/pull/637)
         - [X] [Comparing performance for synchronous and asynchronous gRPC servers on ACA](https://github.com/futurewei-cloud/alcor-control-agent/issues/253)
         - [X] [ACA Async gRPC server and thread pool implementation](https://github.com/futurewei-cloud/alcor-control-agent/pull/255)
         - [X] [gRPC channel warm-up](https://github.com/futurewei-cloud/alcor/pull/670)
         - [X] [ACA adjustable thread pool size based on host core number](https://github.com/futurewei-cloud/alcor-control-agent/pull/256) (stretch goal)
         - [ ] [Host ip lookup optimization](https://github.com/futurewei-cloud/alcor-control-agent/pull/258) (__Under Review__)
         - [ ] Change from shared completion queue to one completion queue (stretch goal)
       - [X] [Performance report for channel optimization](https://github.com/futurewei-cloud/alcor-perf/pull/7)
    - [ ] [Fix ACA crash issue when concurrently processing a large number of GoalStates](https://github.com/futurewei-cloud/alcor-control-agent/issues/248)
* [Alcor Control Agent major refactor for ultimate performance](https://github.com/futurewei-cloud/alcor/issues/639)
    - [ ] ACA perf profiling for aca/ovs interaction improvement
       - [X] [perf profiling for new channel mechanism of ovs connection/flows](https://github.com/futurewei-cloud/alcor-perf/pull/8)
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
    - [ ] ACA threading model to support high-concurrency (stretch goal)
    - [ ] ACA memory footprint investigation and optimization (stretch goal)

### New Features Development 
- [ ] Feature E2E Integration
    - [X] Routing rule update new scenario E2E
       - [X] [RM supports routing rule update](https://github.com/futurewei-cloud/alcor/pull/624)
       - [X] [DPM v2.0 supports routing rule update](https://github.com/futurewei-cloud/alcor/pull/664)
       - [X] [Support OVS programming of routing rules in ACA](https://github.com/futurewei-cloud/alcor-control-agent/pull/254)
       - [X] [Routing rule scenario tests](https://github.com/futurewei-cloud/alcor/issues/669)
         - [X] Network-level routing table update
         - [X] Subnet-level routing table update
         - [X] Scenario 1: Step 1 Create subnet/port/router, Step 2 attach Subnet to router, Step 3 Add routing rule
         - [X] Scenario 2: Step 1 Create subnet/router and attach subnet with router, Step 2 create port, Step 3 add routing rule
         - [X] Scenario 3: Step 1 Create subnet/router and attach subnet with router, Step 2 add routing rule, Step 3 create port 
   - [X] Prototype per-VM multi ports scenarios
   - [ ] UT enhancement for routing rule update in ACA and DPM
   - [ ] ACA to support GS 2.0 for routing rule update (stretch goal)
   - [ ] Data Plane Manager 3.0 to support GS 2.0 and L2/L3 end-to-end (stretch goal)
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
   - [ ] Topic I: Rule optimizer for fast lookup
   - [ ] Topic II: Topology-aware state reconciliation (stretch goal)
   - [ ] Topic III: Multi-service rule conflict detection and resolution (stretch goal)

### Alcor Fundamental
* Alcor DevOps and CI/CD enhancement
    - [ ] [Support ACA build and deployment in Jenkins pipeline](https://github.com/futurewei-cloud/alcor/issues/615)
    - [X] Alcor busybox pingtest script fix and enhancement to support all existing E2E scenarios. 
    - [X] Cover Alcor API GW in the busybox ping test
    - [X] AWS Jenkins environment hot fix
* Alcor autoscaling support
    - [ ] [Enable Horizontal Pod Autoscaler (HPA) for Alcor deployment](https://github.com/futurewei-cloud/alcor/issues/635) (__PR under review!__)
    - [ ] [Enable Cluster Autoscaler (CA) for Alcor deployment](https://github.com/futurewei-cloud/alcor/issues/636)
* Fix bugs
    - [X] [VPC mgr: /segments/createDefaultTable API creating default segment table for network takes too long](https://github.com/futurewei-cloud/alcor/issues/626)

### University Collaboration (stretch goal)
* VPC-based implementation for Message Queue scale path (Min Chen/Luyao) - ETA 8/15 e2e func, start perf testing
* Scalability test framework for 1M nodes regions and 100K ports VPC (Jiawei/Min Chen) - ETA 8/30
* ML-based on-demand programming (Yan Yu/Shuang Liang) - Req. cleared, ETA 8/4 for related works

### Nice to have 
* [Rest Documents](https://github.com/futurewei-cloud/alcor/pull/177) 