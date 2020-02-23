Step by step deployment on clean ubuntu 16.04 physical machine

## Build and Deployment

### Base machine setup
1. Install latest git version
   1. add-apt-repository ppa:git-core/ppa
   1. apt-get update
   1. apt-get install git
1. Install docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/
1. Clone and setup Alcor Control Agent + Mizar:
   1. cd ~/dev
   1. git clone --recurse-submodules https://github.com/futurewei-cloud/mizar-mp
   1. cd ~/dev/mizar-mp && git submodule update --init --recursive
   1. ./build/build.sh
1. Install python3.6 if  running Ubuntu 16.04: https://www.tecmint.com/install-python-in-ubuntu/
1. python3.6 -m pip install netaddr
1. python3.6 -m pip install docker
1. Run AlcorControlAgent/mizar/kernelpatch.sh and reboot the OS as required

### Kafka Deployment
Install and run this Kafka Docker image: https://hub.docker.com/r/spotify/kafka/
1. docker pull spotify/kafka
1. docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=`docker-machine ip \`docker-machine active\`` --env ADVERTISED_PORT=9092 spotify/kafka --name alcor-kafka
Default port 9092 for Kafka was used, you can change to another port if needed, but you will need to change the Alcor configuration file under AlcorController/src/resources/application.properties

### Controller Deployment
1. cd ~/dev/mizar-mp/AlcorController
1. ./scripts/build.sh
1. ./scripts/deploy.sh

### Host Deployment
1. cd ~/dev/mizar-mp/AlcorControlAgent/test/e2e_tests
1. (optional) Modify the test code to change the number of host: vim test_aca_mizar.py
(default is 10, change line 24 "n_aca_droplets" to the desired number between 1-100)
1. Execute the host deployment script: python3.6 -W ignore -m unittest test_aca_mizar.py

## End to End Testing

### Endpoint Creation and Dataplane Programming

Call Alcor controller to program dataplane
1. cd ~/dev/mizar-mp/AlcorController
2. ./scripts/sampeVpcTest.sh localhost 8080 false

### Connectivity Testing
1. docker exec -it ephost_0 /bin/bash
2. (to look at Alcor Control Agent and Mizar logs) tail -f /var/log/syslog
3. (using ping) ip netns exec vpc-ns-99d9d709-8478-4b46-9f3f-2206b1023fd3 ping 10.0.0.7
4. (install and use fping) apt-get install fping
5. ip netns exec vpc-ns-99d9d709-8478-4b46-9f3f-2206b1023fd3 fping -g 10.0.0.7 10.0.0.15