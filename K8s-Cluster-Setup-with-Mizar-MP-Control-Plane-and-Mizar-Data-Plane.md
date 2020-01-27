To start deploy deployment on existing K8s cluster, skip to "Build and Deployment" step.
Instructions to deploy a new AWS EKS cluster with Mizar-MP
System Requirement
Before testing, the followings are required:
1.	Ubuntu version: 18.04-Bionic or up – lower version of Ubuntu does not work well with this deployment (several build error).
2.	Pure Ubuntu or VirtualBox & Ubuntu recommended. Ubuntu WSL on top of MS Windows is not working well with docker. 
3.	VPC limit check per region – it allows only up to 5 VPC per region in Futurewei’s current AWS environment. For example, us-east and us-west regions are almost full.
Setup Testing Environment – AWS and Kubernetes CLI 
One way to deploy K8s on AWS is the follow: 
Instruction web page : https://medium.com/containermind/how-to-create-a-kubernetes-cluster-on-aws-in-few-minutes-89dda10354f4
Based on the instruction from the web page, install AWS cli and Kubernetes CLI.
1.	Preparation: AWS account, AWS access key ID (Access key & Secret Access Key)
2.	Follow 1 ~ 5 of the Instruction web page.

3.	Create an AWS S3 bucket
aws s3api create-bucket --bucket ${bucket_name} --region us-west-2 --create-bucket-configuration LocationConstraint=us-west-2 

(**Location  error without  “--create-bucket-configuration LocationConstraint=us-west-2”)

aws s3api put-bucket-versioning --bucket ${bucket_name} --versioning-configuration Status=Enabled

4.	Follow 7~8 of the Instruction web pages.
5.	Create a Kubernetes cluster definition. In this example, VPC cluster name is ericli2.k8s.local and you can change it.

kops create cluster
--master-count=1
--node-count=3
--node-size=t2.xlarge
--zones=us-east-1a
--name=ericli2.k8s.local  
--image=ami-0a1262fb77d0911ef
--yes

6.	Create Public & Private Key pair.
ssh-keygen

-	If a user enters a key name (e.g. mizar-mp-test), it generates public key (e.g. mizar-mp-test.pub) and private key (mizar-mp-test) pair. Upload public key to AWS as followings. This command may change public key name as ${UserDefinedClusterName}+Fingerprint value. So, check the actual key name and change the private key file name accordingly.
kops create secret sshpublickey admin -i ~/mizar_mp_test.pub --name ${ UserDefinedVpcClusterName}
7.	kops update cluster --name ${ UserDefinedVpcClusterName}
8.	kops validate cluster // It takes time, so wait and try several times until every node is ready
Build and Deployment
Data Plane Deployment (AI: Phu)
To deploy Mizar simply do the following:
1.	kubectl apply -f https://raw.githubusercontent.com/futurewei-cloud/mizar/master/etc/k8s/kube-mizar.yaml
2.	To validate that the deployment is complete, run
i.	kubectl get pods -o wide --all-namespaces | grep transit | awk '{print $4}'
ii.	And verify that all statuses are "Running"
Host Control Agent Deployment (AI: Eric)
1.	Get the latest code on each K8s node and on the machine with kubectl setup:
i.	git clone --recurse-submodules -j8 https://github.com/futurewei-cloud/alcor-control-agent.git ~/alcor-control-agent
2.	Build the Control Agent each K8s node (may take 10-15mins to build the dependencies):
i.	cd ~/alcor-control-agent/etc/k8s/images/scripts && sudo ./aca-node-init.sh   // aca-node-init.sh script is composed of 6 sections. In case there is an error, run each section one by one. Then it may work.
3.	Start the Control Agent daemon set on the machine with kubectl setup:
i.	cd ~/alcor-control-agent/etc/k8s && ./aca-cluster_init.sh
Controller Deployment (AI: Liguang)
1.	Deploy Redis
i.	cd ~/alcor
ii.	kubectl apply -f ./kubernetes/db/redis-deployment.yaml
iii.	kubectl apply -f ./kubernetes/db/redis-service.yaml
iv.	kubectl get svc redis-master
2.	Update controller with latest redis configuration
i.	RedisClusterIP=$(kubectl get service redis-master -o jsonpath="{.spec.clusterIP}")
ii.	RedisPort=$(kubectl get service redis-master -o jsonpath="{.spec.ports[*]['port']}")
iii.	sed -e "s/\${redis_host}/${RedisClusterIP}/" -e "s/\${redis_port}/${RedisPort}/" ./src/resources/application-k8s-template.properties > ./src/resources/application-k8s.properties
3.	Update controller with latest host IP and Mac
i.	kubectl get node -o wide | grep mizar
ii.	For each node with kernel-version containing mizar, update ./config/machine.json with its host IP (i.e. Internal-IP) and host mac (by ssh into the node and do ifconfig eth0, e.g., ssh -i ./kops ubuntu@54.237.195.41 -t sudo ip addr show eth0 | grep "ether\b" | awk '{print $2}'.

4.	Build a docker container for controller and push to registry
i.	sudo ./script/build.sh
ii.	sed -e "s/\${DevEnv}/k8s/" -i Dockerfile
iii.	MyCtrlImage=<Controller image name of your choice> 
             MyCtrlImage=<your docker id>/<Controller image name of your choice>
   e.g., MyCtrlImage=fwnetworking-controller //alphabet, numbers,-, not ‘\’  
         MyCtrlImage=kimeunju108/fwnetworking-controller
iv.	sudo docker build -t $MyCtrlImage .
v.	sudo docker login
vi.	sudo docker push $MyCtrlImage:0.1
5.	Clean up before deployment
i.	kubectl delete svc alcor
ii.	kubectl delete deployment alcor
6.	Deploy Controller app
i.	sed -e "s|\${ControllerImage}|${MyCtrlImage}|" -i kubernetes/app/controller-deployment.yaml // delimeter / => | when value include “/” in the textlike directory path
ii.	kubectl apply -f kubernetes/app/controller-deployment.yaml
iii.	kubectl get deployments -o wide
7.	Deploy Controller service
i.	kubectl expose deployment alcor --type=LoadBalancer --name=alcor
ii.	kubectl get svc -o wide
iii.	kubectl get po -A
CNI-plugin Deployment (AI: Hong)
1.	Build cni plugin from source code, if have not done so before
i.	git clone https://github.com/futurewei-cloud/mizar-mp.git
ii.	cd mizar-mp/cniplugin/cmd
iii.	go build -o mizarmp // go lang version go1.12.x verified & recommended to install
2.	copy the built mizarmp binary to /opt/cni/bin/
i.	sudo cp mizarmp /opt/cni/bin
3.	put mizarmp.conf file under /etc/cni/net.d/, and remove any other files if any
assuming the alcor controller service URL is http://10.138.0.9:8080 , and the host is registered as "ephost_0". To find the URL, 
kubectl get svc -o wide
External IP and port (maybe 8080) are the information replaced. 
{
  "cniVersion": "0.3.1",
  "name": "mizarmp-test",
  "type": "mizarmp",
  "mpurl": "http://10.138.0.9:8080",
  "subnet": "a87e0f87-a2d9-44ef-9194-9a62f178594e",
  "project": "3dda2801-d675-4688-a63f-dcda8d327f50",
  "hostId": "ephost_0"
}

Sanity Testing (AI: Hong)
Show how to deploy two containers in the subnets and verify connectivity
1.	kubectl run --image=nginx --replicas=2
2.	kubectl apply -f https://github.com/luksa/kubernetes-in-action/blob/master/Chapter08/curl.yaml //if there is an error, make the yaml file in local directory and it may be fine.
3.	kubectl get pod -o wide
4.	assuming the nginx pods created have ip addr as ip-a & ip-b, respectively, run
i.	kubectl exec curl ping ip-a,
ii.	kubectl exec curl curl http://ip-b


## Netdata monitoring integration (AI: Eric):
1. Install helm https://helm.sh/docs/intro/install/
2. Use netdata Helm chart for kubernetes deployments: https://github.com/netdata/helmchart
   1. `helm install ./netdata -g --set service.type=LoadBalancer`
3. Access netdata dashboard by:
   1. `kubectl get services` to find the "EXTERNAL-IP" of "netdata" service
   2. Web browser URL: [EXTERNAL-IP of netdata]:19999