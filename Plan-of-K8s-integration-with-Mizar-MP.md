Plan:
	1. Phase one host integration by 1/2 (low risk)
	2. Phase two E2E integration by 1/9  (unknown risk)

Work Items:
	1. K8s cluster pre-configuration 
		a. Download and build mizar and its dependency (done)
		b. Load XDP program (done)
		c. Kernel patch ( Action item: tested and integrated with K8s cluster pre-configuration flow)
	2. Mizar transit daemon deployment as K8s DaemonSet 
		a. Status: deployment flow done and tested on AWS,  to be tested for on-premise SC machines
	3. ACA deployment as K8s DaemonSet
		a. Status:  plan to research on DaemonSet usage pattern for other host agents (separate pod or on the same pod as Transit Daemon)
		b. Challenge: to shorten build time of ACA and its dependency (ep. gRPC)
	4. Controller deployed with K8s
		a. Challenge: to sort out the boostrap issue 

Supported User Scenarios:
	1. Users wants to upgrade existing K8s clusters and use Alcor/Mizar for container networking provisioning and connectivity
	2. Users wants to create new K8s clusters with user-selected OS (eg. Debian GNU/Linux)  and install Alcor/Mizar for container networking provisioning and connectivity
	3. Users wants to create new K8s clusters and tries out Alcor/Mizar (trial with the provided limited OS version)
