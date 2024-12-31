install

install docker

install kubectl

> sudo snap install kubectl --classic
> kubectl version --client

install minikube

> curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
> sudo install minikube-linux-amd64 /usr/local/bin/minikube
> minikube version

Starting with minikube with docker driver

> minikube start --driver=docker
> minikube status
> kubectl cluster-info
> kubectl config view
> kubectl get nodes
> kubectl get pods
> minikube dashboard

https://medium.com/@subhampradhan966/setup-kubernetes-kubectl-and-minikube-on-ubuntu-22-04-lts-ca9e39c35d8a

