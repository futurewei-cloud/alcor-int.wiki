Step by step instructions to deploy a new AWS EKS cluster with Mizar-MP

## Build and Deployment

### Data Plane Deployment (AI: Phu)
To deploy Mizar simply do the following:

1. `kubectl apply -f https://raw.githubusercontent.com/futurewei-cloud/mizar/master/etc/k8s/kube-mizar.yaml`
2. To validate that the deployment is complete, run 
    1. `kubectl get pods -o wide --all-namespaces | grep transit | awk '{print $4}' `
    2. And verify that all statuses are "Running"

### Host Control Agent Deployment (AI: Eric)

1. Get the latest code on each K8s node and on the machine with kubectl setup:
    1. `git clone --recurse-submodules -j8 https://github.com/futurewei-cloud/alcor-control-agent.git ~/alcor-control-agent`
2. Build the Control Agent each K8s node (may take 10-15mins to build the dependencies):
    1. `cd ~/alcor-control-agent/etc/k8s/images/scripts && sudo ./aca-node-init.sh`
3. Start the Control Agent daemon set on the machine with kubectl setup:
    1. `cd ~/alcor-control-agent/etc/k8s && ./aca-node-init.sh`

### Controller Deployment (AI: Liguang)

### CNI-plugin Deployment (AI: Hong)

## Sanity Testing (AI: Hong)
Show how to deploy two containers in the subnets and verify connectivity