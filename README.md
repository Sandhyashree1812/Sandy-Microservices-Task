
## 1. Project Title: Microservices Deployment Using Kubernetes

============================================================== 

## 2. Project overview

The objective is to deploy a multi-service application using Kubernetes.

Our application consists of four independent Node.js microservices:
- User Service
- Product Service
- Order Service
- Gateway Service
Each service performs a specific responsibility. Rather than running the application as one large monolithic application, we separate functionality into independently deployable services.

We will containerize the services using Docker and deploy them on a local Kubernetes cluster using Minikube. 

----------------------------------------------------------------- 

Notes:
What problem does this project solve?
Without orchestration, developers must manually start services, manage ports, ensure services can communicate, restart failed applications, and scale them.

Kubernetes helps automate these responsibilities through:
- Deployment management
- Container scheduling
- Service discovery
- Health monitoring
- Restarting failed containers
- Scaling replicas
- Controlled rolling updates

--------------------------------------------------------------------------- 

3. Project architecture


   <img width="503" height="251" alt="image" src="https://github.com/user-attachments/assets/04f37aa4-c1d4-4fb1-ad4f-ce4c5f6f7d28" />


---------------------------------------------------------------------

4. Understanding the architecture


<img width="1793" height="1254" alt="image" src="https://github.com/user-attachments/assets/5b429177-b0d5-4600-8b75-10aa083a2c74" /> 


Components

Component              	Port	                Responsibility
User Service	          3000	                Provides user information
Product Service        	3001	                Provides product information
Order Service	          3002	                Handles order requests
Gateway Service	        3003	                Routes requests to backend services

--------------------------------------------------------------------------- 

Notes:
Request flow example
Suppose a client wants user details.
1. Client requests /api/users.
2. Request reaches Gateway Service on port 3003.
3. Gateway calls User Service using Kubernetes DNS:
   http://user-service:3000/users
4. User Service responds with user information.
5. Gateway returns the response to the client.
Similarly:
- /api/products ΓåÆ Product Service
- /api/orders ΓåÆ Order Service
Important: The Gateway is the entry point. Backend services communicate internally through Kubernetes Services and DNS rather than relying on hardcoded container IP addresses.

------------------------------------------------------------------------------ 


5. Technologies used

. Docker: 
  Packages each microservice into a container image. 

. Kubernetes: 
  Orchestrates and manages containers.

. Minikube
  Runs a local Kubernetes cluster.

. Node.js / Express
  Implements the application microservices.  
  

  Technology	                Why we're using it
  -----------                -----------------------  
  Docker	                    Build and package images
  Kubernetes	                Deploy, monitor, restart and scale containers
  Minikube	                  Local Kubernetes environment
  kubectl	                    Interact with the cluster
  YAML	                      Define Deployments and Services
  GitHub	                    Source code and project submission

-----------------------------------------------------------------------------


6. Kubernetes concepts in this project

Concept	                                        Purpose
Pod	                                            Runs one or more containers
Deployment	                                    Manages replicas and application updates
Service	                                        Provides stable networking and DNS
ClusterIP	                                      Internal service communication
Readiness                                       Probe	Determines whether a container can receive traffic
Liveness Probe	                                Determines whether a container should be restarted
Resource Requests	                              Declares resources needed for scheduling
Resource Limits	                                Restricts maximum resource consumption
Ingress	                                        Optional HTTP routing into the cluster

------------------------------------------------------------------------------------- 

7. Project implementation phases
   
1. Phase 1 Understand the existing application
   Inspect the four microservices, endpoints, Dockerfiles, and dependencies.

2. Phase 2 Environment setup
   Start Docker Desktop, install Minikube, and verify Kubernetes.
   
4. Phase 3 Docker images
   Build images for all four services and load them into Minikube.
   
6. Phase 4 Kubernetes Deployments
   Create deployment manifests with replicas, labels, resources, environment variables and probes.
   
8. Phase 5 Kubernetes Services
   Create ClusterIP Services and establish internal DNS-based communication.
   
10. Phase 6 Deploy and validate
   Apply YAML, inspect Pods, test health endpoints and gateway routes.

12. Phase 7 Optional Ingress
   Configure external routing if time and environment permit.

14. Phase 8 Documentation and submission
   README, screenshots, troubleshooting, and submission ZIP. 

-------------------------------------------------------------------------------- 

8. Final deliverable structure

   Kubernetes-Assessment/

 Microservices/
    user-service/
    product-service/
    order-service/
    gateway-service/
    docker-compose.yml

 submission/
     deployments/
        user-deployment.yaml
        product-deployment.yaml
        order-deployment.yaml
        gateway-deployment.yaml
    
   services/
        user-service.yaml
        product-service.yaml
        order-service.yaml
        gateway-service.yaml
    

     screenshots/
     README.md


--------------------------------------------------------

Phase 1 Inspect the application 

====================================

Step 1: Navigate to project

Run:
cd C:\Users\sandy\Kubernetes-Assessment\Microservices

--------------------------------------- 

Step 2: Check the four services
Get-ChildItem

<img width="582" height="247" alt="image" src="https://github.com/user-attachments/assets/cf94ed58-af2f-4822-9e84-fb58a8fa9c6d" />

------------------------------------ 

Step 3: Verify application files

Run:
Get-ChildItem user-service 

Note:
This command lists the project directories and files. It helps identify the individual microservices and understand the existing application structure before deployment.

<img width="560" height="198" alt="image" src="https://github.com/user-attachments/assets/de06dc26-ee64-4867-89af-a3bcfbe9d61a" />


Run:
Get-ChildItem product-service


<img width="488" height="173" alt="image" src="https://github.com/user-attachments/assets/7027e348-1b7f-482b-a946-c9561ed2bad6" />



Run:
Get-ChildItem order-service 


<img width="557" height="172" alt="image" src="https://github.com/user-attachments/assets/941d5f56-e066-4329-b7d9-7214f971b19f" />



Run:
Get-ChildItem gateway-service


<img width="494" height="199" alt="image" src="https://github.com/user-attachments/assets/48267b08-5e7b-4738-bbb6-e1f8eb464e55" />



---------------------------------------------------- 

Step 4: Understanding existing endpoints

Service	                      Endpoint	          Port
User	                        /users	            3000
Product	                      /products	          3001
Order	                        /orders	            3002
Gateway	                      /api/users	        3003
Gateway	                      /api/products	      3003
Gateway	                      /api/orders	        3003

note: Each service also has /health.

Notes:
Why this phase? We verify that the application already exists and avoid rewriting working code.

----------------------------------------------------------

## Phase 2 Environment setup 

=============================== 

We need Docker Desktop and Minikube.


. First verify Docker Desktop is running:
Run: docker ps 

<img width="410" height="62" alt="image" src="https://github.com/user-attachments/assets/6d25a3b7-96c8-4de5-b7ea-205a8f1acf09" />

Note:
This command verifies that Docker Desktop is running and that the Docker engine is accessible. Docker is required to build and run the container images used by the microservices and Minikube environment.

-----------------------------------------

. Then check:
Run: minikube version 

<img width="613" height="131" alt="image" src="https://github.com/user-attachments/assets/f9ddc3d9-9f0e-4b08-9d43-ea02223e741d" /> 

Note:
This command checks whether Minikube is installed and displays its installed version. Minikube provides a local Kubernetes cluster for development and testing without requiring a cloud-based Kubernetes environment.


------------------------------------------- 

. If Minikube is missing:
Run: winget install -e --id Kubernetes.minikube 


<img width="644" height="227" alt="image" src="https://github.com/user-attachments/assets/5c48156d-e3df-4b7e-81ef-aa50af1b9a72" />

It is installed successfully. 

-------------------------------------------------

. Verify:
Run: minikube version 

<img width="499" height="68" alt="image" src="https://github.com/user-attachments/assets/298fa465-3f88-4098-944c-e7a083cf0128" />

---------------------------------------------

. Start the cluster:
Run:
minikube start --driver=docker 

<img width="629" height="332" alt="Screenshot 2026-12-07 171838" src="https://github.com/user-attachments/assets/6f7df6b3-c5ed-4caf-b1fd-0ad64d443dd5" />

Note:
This command starts a local Kubernetes cluster using Docker as its driver. It creates the environment in which the microservices will be deployed and managed. 

------------------------------

Verify:
Run:kubectl get nodes

Note:
This command verifies that Kubernetes is accessible and that the cluster node is ready to accept workloads. A Ready status indicates that the node is operational. 


<img width="491" height="56" alt="Screenshot 2026-12-07 172037" src="https://github.com/user-attachments/assets/dcdfd05c-6482-47c5-98b1-130f5d98f647" />


Expected node status: Ready.

----------------------- 

## Gateway and Microservices Verification


  ============================================== 

Note: Gateway API requests

The /api/users, /api/products, and /api/orders requests validate that the Gateway can route requests to the appropriate backend services and return their responses. This verifies application-level communication rather than merely confirming that the Kubernetes resources exist. 

---------------------------------------------------- 
  
  Step 1 Port-forward Gateway
  
  test Gateway-to-service communication:
  
  Open a second PowerShell window and run:
   kubectl port-forward svc/gateway-service 3003:3003  
  
  
  <img width="687" height="130" alt="image" 
src="https://github.com/user-attachments/assets/2fdb75fd-d13b-41fa-a156-6072bf7ba325" />
  
  
  Note: keep this terminal open and running. 

  Note: This command forwards traffic from local port 3003 to port 3003 on the Gateway Service. It enables testing the application from the local machine without requiring an external load balancer.
  
  -------------------------------------------------------------------- 
  
  Step 2 Open a second PowerShell window
  
  
  Run:
  curl.exe http://localhost:3003/health 
  
  <img width="489" height="36" alt="image" 
src="https://github.com/user-attachments/assets/93a6e988-fe41-4742-ab70-da7d44e126b6" />

  Note:
  This command sends a request to the Gateway health endpoint. A successful response confirms that the Gateway is reachable and responding to HTTP requests. 

  ----------------------------------- 
  
  curl.exe http://localhost:3003/api/users 
  
  <img width="491" height="35" alt="image" 
src="https://github.com/user-attachments/assets/87f9b32d-0614-4d7a-9dab-2d521e4ed7af" />
  
  
  curl.exe http://localhost:3003/api/products 
  
  <img width="511" height="32" alt="image" 
src="https://github.com/user-attachments/assets/eee2e412-4824-4c8c-89f8-9c3494df602f" />
  
  
  curl.exe http://localhost:3003/api/orders 
  
  <img width="510" height="59" alt="image" 
src="https://github.com/user-attachments/assets/0c4f8c59-fc31-42d9-af3c-5b3b0c2e6746" />
  
  
Note:  These validate Gateway and backend connectivity. 
  
  
  ---------------------------------- 
  
  Also Verify:
  
  Run: kubectl get pods -o wide 
  
  <img width="602" height="171" alt="image" 
src="https://github.com/user-attachments/assets/624fc02f-fc5f-4edb-940a-a6920a77784b" />
  
  ---------------------------------- 
  
  Run: kubectl get services 
  
  <img width="409" height="114" alt="image" 
src="https://github.com/user-attachments/assets/a2164e55-5f5c-4157-beee-5f9bbcc05797" /> 

---------------------------------------- 

Run: docker build -t user-service:1.0 ./user-service 

Note:
This command builds a Docker image for the User Service and assigns it the tag user-service:1.0. The same process is followed for Product, Order, and Gateway services so that each microservice can be packaged and deployed independently.

<img width="620" height="353" alt="Screenshot 2026-12-07 172638" src="https://github.com/user-attachments/assets/d797f420-5822-4341-956b-0e1b25e0461e" />


Run: docker build -t product-service:1.0 ./product-service 

<img width="646" height="359" alt="Screenshot 2026-12-07 172742" src="https://github.com/user-attachments/assets/08223a9d-b16f-4464-8b01-a2e3fbdf9ee7" />

Run: docker build -t order-service:1.0 ./order-service 


<img width="629" height="355" alt="Screenshot 2026-12-07 172912" src="https://github.com/user-attachments/assets/ca9a8eec-2942-4e27-8675-664f201d7b54" />


Run: docker build -t gateway-service:1.0 ./gateway-service 

<img width="639" height="359" alt="Screenshot 2026-12-07 172957" src="https://github.com/user-attachments/assets/b60a663e-454a-4e56-a767-d4f1af530c0a" />

Loading Docker images into Minikube:

Note:
The images are made available to the Minikube environment so that Kubernetes can use them when creating the application Pods. This is important when using locally built images instead of pulling them from a public image registry.

<img width="565" height="88" alt="Screenshot 2026-12-07 173557" src="https://github.com/user-attachments/assets/d44ea110-950c-40ae-bbca-ccd461da20d3" />

<img width="539" height="222" alt="Screenshot 2026-12-07 173707" src="https://github.com/user-attachments/assets/b77d3419-5acc-49da-8510-9cea0cede403" />

Creating folders:

<img width="584" height="142" alt="Screenshot 2026-12-07 174457" src="https://github.com/user-attachments/assets/d3541a62-cecd-4fc7-bcc8-d60b12305939" />


<img width="565" height="137" alt="Screenshot 2026-12-07 174526" src="https://github.com/user-attachments/assets/2b6baec5-7be2-4f00-9b2e-61754f807a6c" /> 

<img width="581" height="172" alt="Screenshot 2026-12-07 174609" src="https://github.com/user-attachments/assets/719808b5-0c09-49dd-96b1-f9cf82621dcd" /> 

adding confg details to deployments.yaml and services.yaml:

<img width="505" height="208" alt="Screenshot 2026-12-07 175108" src="https://github.com/user-attachments/assets/70f222fe-6698-46b5-8acc-8dc923c1f28a" />

<img width="531" height="368" alt="Screenshot 2026-12-07 175147" src="https://github.com/user-attachments/assets/c8a47a82-bdc7-4dd0-bb37-444de44d86b8" />




## Kubernetes Deployment Verification

### Apply Kubernetes manifests

Run: kubectl apply -f .\submission\deployments\deployments.yaml 

Note:
This command applies the Deployment configuration to Kubernetes. Deployments define the desired application state, including container images, replicas, labels, resource requirements, and health probes where configured. Kubernetes then creates and manages the corresponding Pods.

<img width="539" height="82" alt="Screenshot 2026-12-07 175258" src="https://github.com/user-attachments/assets/cebf0e36-775e-4641-b663-3c3fb2ef0796" />


Run: kubectl apply -f .\submission\services\services.yaml

Note:
This command creates the Kubernetes Services that provide stable network access to the microservices. Services allow application components to communicate without depending on individual Pod IP addresses.

<img width="506" height="107" alt="Screenshot 2026-12-07 175229" src="https://github.com/user-attachments/assets/88a73f66-cda1-456b-bac3-d90ac327136f" /> 


-------------------------------------------------- 

### Verify Kubernetes resources

Run: kubectl get pods 

Note: 
This command displays the Pods created by Kubernetes and their current status. It is used to confirm whether the application workloads have started successfully.

<img width="455" height="83" alt="Screenshot 2026-12-07 175531" src="https://github.com/user-attachments/assets/93377816-f21a-40bd-93fe-dba946d59cad" /> 

-------------------------------------------------

Run: kubectl get deployments

Note: 
This command displays the Deployments and their desired and available replica counts. It helps verify whether Kubernetes has created the application instances according to the configured specification.


<img width="476" height="82" alt="Screenshot 2026-12-07 175427" src="https://github.com/user-attachments/assets/ab7bdbf2-9556-4ffc-983e-1772b4208ec3" />

------------------------------------ 

Run: kubectl get pods -o wide

Note: 
This command provides additional Pod details, including node placement and IP addresses. It helps with troubleshooting and understanding how workloads are scheduled in the cluster. 


<img width="602" height="171" alt="Screenshot 2026-12-07 181816" src="https://github.com/user-attachments/assets/785c5321-6aff-4f4e-a1bc-9fb72d9cecd4" />

Run: kubectl get services

Note:
This command lists the Kubernetes Services, their types, cluster IP addresses, and exposed ports. It verifies that service discovery and networking resources have been configured.

<img width="505" height="109" alt="Screenshot 2026-12-07 175557" src="https://github.com/user-attachments/assets/90f02fb8-10b5-4b9d-abed-a58931c67145" />  


---------------------------------------- 


Run: kubectl describe pods 

Note:
This command provides detailed information about Pods, including their configuration, conditions, events, and container status. It is useful for diagnosing scheduling issues, startup failures, and other deployment problems.

Note: This output is very long

<img width="611" height="422" alt="Screenshot 2026-12-07 180440" src="https://github.com/user-attachments/assets/e143413f-ae92-4083-82b8-d56bb33db861" />

<img width="565" height="415" alt="Screenshot 2026-12-07 180604" src="https://github.com/user-attachments/assets/a70b2700-1fb6-45ca-8e23-a6b7340b32a0" />

<img width="563" height="390" alt="Screenshot 2026-12-07 180622" src="https://github.com/user-attachments/assets/9813a11d-1458-40c6-9927-622d7ad1e9bb" />

<img width="577" height="389" alt="Screenshot 2026-12-07 180640" src="https://github.com/user-attachments/assets/eae6ca67-3b20-4beb-a563-d1661cd3703f" />

<img width="569" height="403" alt="Screenshot 2026-12-07 180703" src="https://github.com/user-attachments/assets/216bd441-ff4f-4e0c-9742-221eb8a34d49" /> 
<img width="562" height="410" alt="Screenshot 2026-12-07 180724" src="https://github.com/user-attachments/assets/4554ca94-ca1e-46ce-a794-5ebc6a8c428c" />

<img width="611" height="362" alt="Screenshot 2026-12-07 180751" src="https://github.com/user-attachments/assets/9dbd3a0a-0942-4e6a-b113-c6acccb5f9f1" /> 

<img width="422" height="410" alt="Screenshot 2026-12-07 180814" src="https://github.com/user-attachments/assets/2ca5eee7-8667-43f1-adb8-d3988bb8a07b" />

<img width="571" height="400" alt="Screenshot 2026-12-07 180821" src="https://github.com/user-attachments/assets/2a07b1a8-6996-4e15-9529-4327e440efdf" />

<img width="571" height="416" alt="Screenshot 2026-12-07 180846" src="https://github.com/user-attachments/assets/6859f00e-f0a3-4cfd-9278-20047a0260b6" />

--------------------------------------------------------------------


kubectl logs deployment/gateway-service

<img width="467" height="50" alt="Screenshot 2026-12-07 181945" src="https://github.com/user-attachments/assets/b5f69180-9c41-4f3a-b0a7-490f98dfaf09" />

Note:
This command displays the Gateway container logs. It helps verify application startup and inspect requests or errors during service communication and troubleshooting. 

------------------------------------------------------- 

Assignment Summary and Outcome

================================= 

This assignment extended the original Docker-based microservices application by introducing Kubernetes orchestration using Minikube.

The existing Node.js application consists of four independent microservices: User Service, Product Service, Order Service, and Gateway Service. Instead of relying only on Docker Compose to run the application, the services were prepared for deployment and management within a local Kubernetes cluster.  

-----------------------

Learning Outcomes:

Through this assignment, we gained practical experience in container orchestration, Kubernetes resource management, Deployment and Service configuration, application networking, health verification, and troubleshooting.

The project demonstrates the transition from running containerized microservices with Docker to deploying and managing them through Kubernetes. It also provides a foundation for further improvements such as replica scaling, rolling updates, and external traffic routing using Ingress.

====================================================== 

Notes:
What We Achieved:

Reviewed and understood the existing microservices architecture, service responsibilities, ports, and API endpoints.

Verified the Docker environment and configured Minikube as a local Kubernetes development cluster.

Built Docker images for the four microservices.

Made the application images available to the Minikube environment.

Created Kubernetes Deployment and Service manifests to define and manage the application workloads.

Configured Kubernetes resources to support application deployment, service discovery, and internal communication.

Applied Kubernetes manifests and inspected the resulting Pods, Deployments, and Services.

Used Kubernetes commands to examine workload status and troubleshoot application resources.

Exposed the Gateway locally using port-forwarding for application verification.

Tested the Gateway health endpoint and the User, Product, and Order API routes.

Documented the implementation steps and validation results using screenshots and command outputs.

===================================  

Conclusion

The assignment successfully demonstrates the deployment workflow and verification of a multi-service application in a local Kubernetes environment. It reinforces how Kubernetes provides a structured approach to managing containerized applications, supporting service discovery, workload management, and operational visibility beyond standalone container execution.
