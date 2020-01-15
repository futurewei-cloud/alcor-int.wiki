Step by step instructions to deploy a new AWS EKS cluster with Mizar-MP

## Build and Deployment

### Data Plane Deployment (AI: Phu)
To deploy Mizar simply do the following:

1. `kubectl apply -f https://raw.githubusercontent.com/futurewei-cloud/mizar/master/etc/k8s/kube-mizar.yaml`
2. To validate that the deployment is complete, run 
    1. `kubectl get pods -o wide --all-namespaces | grep transit | awk '{print $4}' `
    2. And verify that all statuses are "Running"

### Host Control Agent Deployment (AI: Eric)

### Controller Deployment (AI: Liguang)

### CNI-plugin Deployment (AI: Hong)

## Sanity Testing (AI: Hong)
Show how to deploy two containers in the subnets and verify connectivity