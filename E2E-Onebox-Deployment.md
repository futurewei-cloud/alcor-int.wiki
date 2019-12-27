# Step by step deployment

Setup steps on clean ubuntu 16.04 physical machine

## Build and Deployment

### Base machine setup
1. Install git
1. Install docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/
1. Clone and setup Alcor Control Agent + Mizar: https://github.com/futurewei-cloud/alcor-control-agent/blob/master/src/README.md (to be updated to mizar-mp)
1. Install python3.6 if  running Ubuntu 16.04: https://www.tecmint.com/install-python-in-ubuntu/
1. python3.6 -m pip install netaddr
1. python3.6 -m pip install docker
1. Run mizar/kernelpatch.sh

### Kafka Deployment
Install and run this Kafka Docker image: https://hub.docker.com/r/spotify/kafka/
1. docker pull spotify/kafka
1. docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=`docker-machine ip \`docker-machine active\`` --env ADVERTISED_PORT=9092 spotify/kafka --name alcor-kafka
Default port 9092 for Kafka was used, you can change to another port if needed, but you will need to change the Alcor configuration file under alcor/src/resources/application.properties

### Controller Deployment
1. cd ~/dev
1. ~/dev# git clone https://github.com/futurewei-cloud/alcor.git (to be removed)
1. apt-get install maven (to be removed)
1. sudo apt-get install openjdk-8-jdk (to be removed)
1. ./scripts/build.sh
1. ./scripts/deploy.sh

### Host Deployment
1. cd ~/dev/mizar-mp/alcor-control-agent/test/e2e_tests
1. (optional) Modify the test code to change the number of host: vim test_aca_mizar.py
(default is 10, change line 24 "n_aca_droplets" to the desired number)
1. Execute the host deployment script: python3.6 -W ignore -m unittest test_aca_mizar.py

## End to End Testing

### Endpoint Creation and Dataplane Programming

1. TBD on calling Alcor controller to program dataplane (To be updated)

### Connectivity Testing
1. docker exec -it ephost_0 /bin/bash
2. (to look at Alcor Control Agent and Mizar logs) tail -f /var/log/syslog
3. (using ping) ip netns exec vpc-ns-99d9d709-8478-4b46-9f3f-2206b1023fd3 ping 10.0.0.7
4. (install and use fping) apt-get install fping
5. ip netns exec vpc-ns-99d9d709-8478-4b46-9f3f-2206b1023fd3 fping -g 10.0.0.7 10.0.0.15