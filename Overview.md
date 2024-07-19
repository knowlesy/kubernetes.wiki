* Worker nodes - host application clusters
* Master node - manage / plan / schedule / monitor nodes 
* ETCD - database that stores information in a key / value format 
* Kube-Scheduler - schedules loading of containers on to the node subject to their requirements / policies (taints etc) 
* Node Controller - takes care of nodes and new nodes joinging
* Replication controller - ensures containers that are in a replication group are able to meet their requirements
* Kube-API Server - enables externals users to manage / monitor the cluster and all the services within it (containers / nodes / service etc ) 
* Run time engine - typically docker which is used to manage containers (container d / rockt are alternatives)
* kubelet - manaages the containers on the nodes 
* Kube-proxy service - ensures that worker nodes can reach each other and containers can communicate between each other 

 