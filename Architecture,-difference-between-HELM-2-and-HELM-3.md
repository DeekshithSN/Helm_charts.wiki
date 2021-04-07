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

In Helm 3 tiller component is removed and helm client directly interacts with kube api server, this is because from k8s 1.6 version RABC objects are released which helps helm to authenticate directly with api server 

in Helm 3 its quite simple all the activities right from managing, rendering and deploying will be done by helm client 

## Differences between Helm 2 and Helm 3   

### obviously 😃😃!!!! The sever side component Tiller is removed 


Yes, Tiller has been removed and that’s a good thing but to understand why we need to get a bit of background. Tiller was a server-side (running on Kubernetes cluster) component of Helm and its main purpose was to make possible for multiple different operators to work with the same set of releases. When Helm 2 was developed, Kubernetes did not yet have role-based access control (RBAC) therefore to achieve mentioned goal, Helm had to take care of that itself. It had to keep track of who and where is allowed to installs what. This complexity isn’t needed anymore as from Kubernetes 1.6 RBAC is enabled by default, so there is no need for Helm to do the same job which can be done natively by Kubernetes and that’s why in Helm 3 tiller was removed completely.

Tiller was also used as a central hub for Helm release information and for maintaining the Helm state. In Helm 3 the same information are fetched directly from Kubernetes API Server and Charts are rendered client-side which makes Helm 3 more “native” and simpler for Kubernetes.

With Tiller gone, also the security model for Helm has been simplified (with RBAC enabled locking down Tiller for use in a production scenario was quite difficult to manage). Helm permissions are now simply evaluated using kubeconfig file. Cluster administrators can, therefore, restrict user permissions at whatever level they want while releases are still recorded in-cluster, and the rest of Helm functionality remains the same.
