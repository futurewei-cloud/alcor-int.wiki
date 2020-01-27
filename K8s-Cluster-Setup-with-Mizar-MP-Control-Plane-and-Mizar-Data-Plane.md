
## Netdata monitoring integration (AI: Eric):
1. Install helm https://helm.sh/docs/intro/install/
2. Use netdata Helm chart for kubernetes deployments: https://github.com/netdata/helmchart
   1. `helm install ./netdata -g --set service.type=LoadBalancer`
3. Access netdata dashboard by:
   1. `kubectl get services` to find the "EXTERNAL-IP" of "netdata" service
   2. Web browser URL: [EXTERNAL-IP of netdata]:19999