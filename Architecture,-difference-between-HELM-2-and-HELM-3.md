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