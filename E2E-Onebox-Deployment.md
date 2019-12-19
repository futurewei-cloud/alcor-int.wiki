## Deployment with one script

TBD...

## Step by step deployment

Setup steps on clean ubuntu 16.04 physical machine

### Base machine setup
Install git
Install docker: https://docs.docker.com/install/linux/docker-ce/ubuntu/
Clone and setup Alcor Control Agent + Mizar: https://github.com/futurewei-cloud/alcor-control-agent/blob/master/src/README.md
Install python3.6 if  running Ubuntu 16.04: https://www.tecmint.com/install-python-in-ubuntu/

### Some of the below steps are included in mizar/bootstrap.sh, but we only need the below:
(reference) https://github.com/pypa/pip/issues/4220
python3.6 -m pip install netaddr
python3.6 -m pip install docker
Run mizar/kernelpatch.sh

### Install and run this Kafka in Docker image: https://hub.docker.com/r/spotify/kafka/
$ docker pull spotify/kafka
$ docker run -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=`docker-machine ip \`docker-machine active\`` --env ADVERTISED_PORT=9092 spotify/kafka --name alcor-kafka

### Setup alcor, run the below on the physical machine:
cd ~/dev
~/dev# git clone https://github.com/futurewei-cloud/alcor.git
apt-get install maven
sudo apt-get install openjdk-8-jdk
$ ./scripts/build.sh
$ ./scripts/deploy.sh

## E2E testing

cd ~/dev/alcor-control-agent/test/e2e_tests
(optional) Modify the test code if needed: root@fw0016588:~/dev/alcor-control-agent/test/e2e_tests# vim test_aca_mizar.py
Execute the e2e test: root@fw0016588:~/dev/alcor-control-agent/test/e2e_tests# python3.6 -W ignore -m unittest test_aca_mizar.py