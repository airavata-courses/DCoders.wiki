## K8S cluster configuration
- We have set up kubernetes with one master and 3 worker nodes
  
![Kubernetes](https://user-images.githubusercontent.com/52463165/166172503-e919c5cd-c858-4491-a3f0-962971c2ae27.png)


## CI/CD setup using [concourse](https://concourse-ci.org/)
- We have setup concourse as a distributed CI/CD tool
- Concourse runs with one master or controller and two workers
- Concourse dashboard view


## Architecture diagram

![](https://github.com/airavata-courses/DCoders/blob/feature/31-mera-data-explore/merradata_service/Architecture%20Diagram.jpeg)
  
  
<img width="630" alt="Screen Shot 2022-04-19 at 12 48 28 AM" src="https://user-images.githubusercontent.com/52463165/166337387-c11345f8-8a1f-4ef2-9370-3cafe35e9c69.png">

<img width="630" alt="Screen Shot 2022-05-03 at 6 03 15 AM" src="https://user-images.githubusercontent.com/52463165/166435754-e57ca718-eceb-4e46-abfe-374d494fafc4.png">



## Merra Data Service
- Build and deploy pipeline gets triggered if something committed to GitHub
- Concourse pipeline is configured in such a way that it builds the docker image -> pushes to docker hub -> deploys to Kubernetes cluster
- Below is the example plot from the service

<img width="630" alt="Screen Shot 2022-04-19 at 12 48 28 AM" src="https://user-images.githubusercontent.com/50166357/166339758-58c239d6-af96-4873-b098-e804801a4b5c.jpeg">

## Dashboard

- All the microservices are deployed into the default namespace.

<img width="630" alt="Screen Shot 2022-04-21 at 3 26 49 PM" src="https://user-images.githubusercontent.com/52463165/164538033-1cfdd24e-356e-4a42-b436-999bd4d9afd3.png">