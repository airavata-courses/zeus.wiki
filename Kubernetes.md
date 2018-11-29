* kubeadm reset
* kubeadm init
* mkdir -p $HOME/.kube
* sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/co
* export KUBECONFIG=/etc/kubernetes/admin.conf
* kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/bc79dd1505b0c8681ece4de4c0d86c5cd2643275/Documentation/kube-flannel.yml
* kubectl get pods --all-namespaces
* kubectl taint nodes --all node-role.kubernetes.io/master-

* apt-get install docker.io
* apt-get update && sudo apt-get install -y apt-transport-https
* curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
* echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
* sudo apt-get update
* apt-get install -y kubelet kubeadm kubectl
* kubeadm init --pod-network-cidr=10.244.0.0/16
* kubectl run hello-minikube --image=k8s.gcr.io/echoserver:1.10 --port=8080 deployment.apps/hello-minikube created