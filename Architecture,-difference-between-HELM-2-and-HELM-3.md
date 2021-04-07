## Architecture of Helm 2

![helm 2](https://miro.medium.com/max/646/1*1lHh6xk05cs9AO3w-vh7iA.jpeg)

In helm 2 we had components like helm client and tiller server pod 

**Helm client**
- Manage charts 
- Communicate with tiller helm server 

**Tiller**
- Helps in rendering charts 
- Also uses rendered charts and deploys to kubernetes cluster by communicating with kube-api-server 

![helm2_archi](https://computingforgeeks.com/wp-content/uploads/2019/12/Kubernetes-helm.png)

## Architecture of Helm 3 

![Helm 3](https://www.padok.fr/hs-fs/hubfs/Images/Blog/helm-3-architecture.png?width=480&name=helm-3-architecture.png)

In Helm 3 tiller component is removed and helm client directly interacts with kube api server, this is because from k8s 1.16 version RABC objects are released which helps helm to authenticate directly with api server 

in Helm 3 its quite simple all the activities right from managing, rendering and deploying will be done by helm client 

**Differences**    