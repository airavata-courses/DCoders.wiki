## Custos setup
### Requirements
 - Create four VMs on jetstream2
 - One for rancher, and three for creating k8s cluster

### Deploy Rancher
 - Download the code 'cloudman'
 - Register rancher instance with domain (request AI/TA)
 - get the hostname by running ``` nslookup <ip-address> ```
 - Update sample.ini and replace controller and agents with the hostname
 - Update `` ansible_user='exouser' ``, `` ansible_user_password='<pwd>' ``, and `` ansible_ssh_private_key_file=<path to id_rsa> `` 