## Deployment with one script

TBD...

## Step by step deployment

Setup steps on clean ubuntu 16.04 physical machine

### Base machine setup
1. Install git
1. Install docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/
1. Clone and setup Alcor Control Agent + Mizar: https://github.com/futurewei-cloud/alcor-control-agent/blob/master/src/README.md
1. Install python3.6 if  running Ubuntu 16.04: https://www.tecmint.com/install-python-in-ubuntu/

### Some of the below steps are included in mizar/bootstrap.sh, but we only need the below:
1. python3.6 -m pip install netaddr
1. python3.6 -m pip install docker
1. Run mizar/kernelpatch.sh

### Install and run this Kafka Docker image: https://hub.docker.com/r/spotify/kafka/
1. docker pull spotify/kafka
1. docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=`docker-machine ip \`docker-machine active\`` --env ADVERTISED_PORT=9092 spotify/kafka --name alcor-kafka

### Setup alcor, run the below on the physical machine:
1. cd ~/dev
1. ~/dev# git clone https://github.com/futurewei-cloud/alcor.git
1. apt-get install maven
1. sudo apt-get install openjdk-8-jdk
1. ./scripts/build.sh
1. ./scripts/deploy.sh

## E2E testing

1. cd ~/dev/alcor-control-agent/test/e2e_tests
1. (optional) Modify the test code if needed: vim test_aca_mizar.py
1. Execute the e2e test: python3.6 -W ignore -m unittest test_aca_mizar.py
1. TBD on calling Alcor controller to program dataplane
1. TBD on how to test connectivity