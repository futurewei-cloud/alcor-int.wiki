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
i.	./script/build.sh
ii.	sed -e "s/\${DevEnv}/k8s/" -i Dockerfile
iii.	MyCtrlImage=<Controller image name of your choice>, e.g., MyCtrlImage=fwnetworking/controller
iv.	sudo docker build -t $MyCtrlImage .
v.	sudo docker login
vi.	sudo docker push $MyCtrlImage:0.1
5.	Clean up before deployment
i.	kubectl delete svc alcor
ii.	kubectl delete deployment alcor
6.	Deploy Controller app
i.	sed -e "s/\${ControllerImage}/${MyCtrlImage}/" -i kubernetes/app/controller-deployment.yaml
ii.	kubectl apply -f kubernetes/app/controller-deployment.yaml
iii.	kubectl get deployments -o wide
7.	Deploy Controller service
i.	kubectl expose deployment alcor --type=LoadBalancer --name=alcor
ii.	kubectl get svc -o wide
iii.	kubectl get po -A
