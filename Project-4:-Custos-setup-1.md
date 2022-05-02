### Requirements
 - Create four VMs on jetstream2
 - One for rancher, and three for creating k8s cluster

### Deploy Rancher
 - Download the code [cloudman](https://airavata.slack.com/files/U030JR7JXDF/F03CA28HZ6J/cloudman.zip)
 - Register rancher instance IP with domain (request AI/TA) - It will look like this, js2-xxx-xxx.jetstream-cloud.org
 - get the hostname by running ``` nslookup <ip-address> ```
 - Update cloudman/cloudman-boot/inventory/sample.ini and replace controller and agents with the hostname
 - Update `` ansible_user='exouser' ``, `` ansible_user_password='<pwd>' ``, and `` ansible_ssh_private_key_file=<path to local machine id_rsa> ``
 - Update cloudman/cloudman-boot/playbook.yml, remove "rke" if present, under the section 'tags: ["controller", "agent", "rke"]'
 - Run the ansible playbook from your local machine, ``` ansible-playbook -i inventory/sample.ini playbook.yml ```

 - `` * The above commands will setup the environment to deploy rancher. Now, install the rancher using helm chart ``
 - Login to jetstream2 VM using ssh, ``` ssh <ip> ```
 - Add helm repo, ``` helm repo add rancher https://releases.rancher.com/server-charts/stable ```
 - ``` kubectl create namespace cattle-system ```
 - Update helm repos, ``` helm repo update ```
 - Install rancher,
   ``` helm install -n cattle-system rancher rancher/rancher --set hostname=HOSTNAME --set ingress.tls.source=letsEncrypt --set letsEncrypt.email="vgadag@iu.edu" --set letsEncrypt.environment="production" --set letsEncrypt.ingress.class=nginx  Step 2 : Bootstrap K8 Cluster on Bare Metals Servers With Rancher ```
 - Replace HOSTNAME with your hostname and email with your email
 - Check if all the services are up and running
   ``` kubectl get all --all-namespaces ```
 -  Follow the document from team [terra](https://github.com/airavata-courses/terra/wiki/Installing-Rancher---Step--1) if you get certificate error while accessing the rancher ui
 - Wait for few minutes to access the rancher from UI
 - Access the rancher UI using hostname:nodeport, nodeport starts from 3000 and above

   ``` kubectl get svc -n ingress-nginx ```

   ``` js2-xxx-xxx.jetstream-cloud.org:<nodeport> ```

 - User name is 'admin' and create password for the first login and follow the 'k8s setup' section to start with k8s cluster setup

<img width="2560" alt="Screen Shot 2022-04-30 at 2 35 44 PM" src="https://user-images.githubusercontent.com/52463165/166118302-b1eead9a-cd9b-4a07-a81c-66e193eb304d.png">

<img width="2560" alt="Screen Shot 2022-04-30 at 2 35 36 PM" src="https://user-images.githubusercontent.com/52463165/166118326-62520fff-f37d-4f4e-92b6-9bbc996a66d9.png">


### Add K8S cluster
 - Login to rancher and click on add cluster

 -  <img width="150" alt="Screen Shot 2022-04-30 at 2 45 17 PM" src="https://user-images.githubusercontent.com/52463165/166118607-93bdd859-0e0d-4965-bafd-a1133de4e105.png">

 - Select 'Create a new kubernetes cluster using existing nodes'

 -  <img width="150" alt="Screen Shot 2022-04-30 at 2 46 29 PM" src="https://user-images.githubusercontent.com/52463165/166118655-4e1d5585-3ab8-4c31-804a-066688974d15.png">

 - Give a name to cluster and scroll down to bottom of the page and click on next
 - Add public ip under the cluster options and select node roles for the first VM and just worker role for the rest of the VM

 -  <img width="300" alt="Screen Shot 2022-04-30 at 2 49 34 PM" src="https://user-images.githubusercontent.com/52463165/166118776-730998c4-25a9-4d36-8dcf-5f70c80a3711.png">

 - Copy the docker command and run in all the VMs and click on done
 - Wait for 5/10 mins and cluster will be in active state

 -  <img width="300" alt="Screen Shot 2022-04-30 at 2 52 54 PM" src="https://user-images.githubusercontent.com/52463165/166118900-c0be33ec-a670-41c1-a52f-90147952f1ed.png">


## Test using Python SDK Client









