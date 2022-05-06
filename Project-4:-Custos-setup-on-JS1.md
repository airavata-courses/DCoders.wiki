## Custos setup steps - Jetstream1
- Create three medium type instances on JS1
- Setup ssh t connect to JS1 instances from you local machine
  - Put your id_rsa.pub key on all three JS1 instances
  - Connecting to instances: 
    - Start SSH agent on your local machine: ``eval $(ssh-agent -s)``
    - Add your private key to ssh agent ``ssh-add ~/.ssh/id_rsa``
    - ``ssh -o ForwardAgent=yes js1UserName@149.XXX.XXX.XXX``

### Setup Rancher and Kubernetes
- Follow the same steps as [JS2](https://github.com/airavata-courses/DCoders/wiki/Project-4:-Custos-setup-JS2)

### Setup kubectl on local and master instance
- On local, copy the kube-config on to ~/.kube/config (you can get it from Rancher UI)
- On master node,
  - Install [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
  - Create ``sudo mkdir -p ~/.kube``
  - Copy the kube-config content into config file
### Setup Custos
- Follow the documentation of all the backing services,
  - [Cert-Manager](https://github.com/airavata-courses/DCoders/tree/feature/30-implement-cd/deployment_scripts/custos/cert-manager)
  - [Keycloak](https://github.com/airavata-courses/DCoders/tree/feature/30-implement-cd/deployment_scripts/custos/keycloak)
  - [Consul](https://github.com/airavata-courses/DCoders/tree/feature/30-implement-cd/deployment_scripts/custos/consul)
  - [Vault](https://github.com/airavata-courses/DCoders/tree/feature/30-implement-cd/deployment_scripts/custos/vault)
  - [MySQL](https://github.com/airavata-courses/DCoders/tree/feature/30-implement-cd/deployment_scripts/custos/mysql)
- Follow the below steps to deploy Custos services to Kubernetes
  - Clone the Custos repo ``git clone https://github.com/apache/airavata-custos.git``
  - ``git checkout develop``
  - Modify root pom.xml 
  - You can follow the documentation of team [CloudElves](https://github.com/airavata-courses/CloudElves/tree/custos-deployment) for the rest 
    of the steps
  - We have built and published the Custos docker image to docker [hub](https://hub.docker.com/u/vinayakasgadag)
  - We faced number of errors while deploying Custos services and couldn't completely deploy all the services since few pods were failing to 
    start
  - We would like to explore Custos beyond the course and deploy services successfully


### Rancher dashboard
    
![Screen Shot 2022-05-05 at 11 36 56 PM](https://user-images.githubusercontent.com/52463165/167062966-247944e8-dca9-4386-8c18-0566a493e8f5.png)

### Kubernetes Dashboard
   
![Screen Shot 2022-05-05 at 11 40 44 PM](https://user-images.githubusercontent.com/52463165/167063250-0480957a-0ab6-45f3-8618-b9c4e8e4e330.png)

### Deployments
   
![Screen Shot 2022-05-05 at 11 42 15 PM](https://user-images.githubusercontent.com/52463165/167063360-c2f8539d-8e8b-4cfe-8633-6dd1fc454495.png)


### Pods
    
![Screen Shot 2022-05-05 at 11 42 58 PM](https://user-images.githubusercontent.com/52463165/167063404-2ff82981-c26a-4721-a555-a12373137f28.png)
 