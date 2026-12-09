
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
   
1. Phase 1 ΓÇö Understand the existing application
   Inspect the four microservices, endpoints, Dockerfiles, and dependencies.

2. Phase 2 ΓÇö Environment setup
   Start Docker Desktop, install Minikube, and verify Kubernetes.
   
4. Phase 3 ΓÇö Docker images
   Build images for all four services and load them into Minikube.
   
6. Phase 4 ΓÇö Kubernetes Deployments
   Create deployment manifests with replicas, labels, resources, environment variables and probes.
   
8. Phase 5 ΓÇö Kubernetes Services
   Create ClusterIP Services and establish internal DNS-based communication.
   
10. Phase 6 ΓÇö Deploy and validate
   Apply YAML, inspect Pods, test health endpoints and gateway routes.

12. Phase 7 ΓÇö Optional Ingress
   Configure external routing if time and environment permit.

14. Phase 8 ΓÇö Documentation and submission
   README, screenshots, troubleshooting, and submission ZIP. 

-------------------------------------------------------------------------------- 

8. Final deliverable structure

   Kubernetes-Assessment/
Γöé
Γö£ΓöÇΓöÇ Microservices/
Γöé   Γö£ΓöÇΓöÇ user-service/
Γöé   Γö£ΓöÇΓöÇ product-service/
Γöé   Γö£ΓöÇΓöÇ order-service/
Γöé   Γö£ΓöÇΓöÇ gateway-service/
Γöé   ΓööΓöÇΓöÇ docker-compose.yml
Γöé
ΓööΓöÇΓöÇ submission/
    Γö£ΓöÇΓöÇ deployments/
    Γöé   Γö£ΓöÇΓöÇ user-deployment.yaml
    Γöé   Γö£ΓöÇΓöÇ product-deployment.yaml
    Γöé   Γö£ΓöÇΓöÇ order-deployment.yaml
    Γöé   ΓööΓöÇΓöÇ gateway-deployment.yaml
    Γöé
    Γö£ΓöÇΓöÇ services/
    Γöé   Γö£ΓöÇΓöÇ user-service.yaml
    Γöé   Γö£ΓöÇΓöÇ product-service.yaml
    Γöé   Γö£ΓöÇΓöÇ order-service.yaml
    Γöé   ΓööΓöÇΓöÇ gateway-service.yaml
    Γöé
    Γö£ΓöÇΓöÇ ingress/
    Γö£ΓöÇΓöÇ screenshots/
    ΓööΓöÇΓöÇ README.md


--------------------------------------------------------

Phase 1 ΓÇö Inspect the application 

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

Phase 2 ΓÇö Environment setup 

=============================== 

We need Docker Desktop and Minikube.


. First verify Docker Desktop is running:
Run: docker ps 

<img width="410" height="62" alt="image" src="https://github.com/user-attachments/assets/6d25a3b7-96c8-4de5-b7ea-205a8f1acf09" />

-----------------------------------------

. Then check:
Run: minikube version 

<img width="613" height="131" alt="image" src="https://github.com/user-attachments/assets/f9ddc3d9-9f0e-4b08-9d43-ea02223e741d" />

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
minikube start --driver=docker 


Verify:
kubectl get nodes


Expected node status: Ready.


## Gateway and Microservices Verification


  ============================================== 
  
  Step 1 ΓÇö Port-forward Gateway
  
  test Gateway-to-service communication:
  
  Open a second PowerShell window and run:
  
> kubectl port-forward svc/gateway-service 3003:3003  
  
  
  <img width="687" height="130" alt="image" 
src="https://github.com/user-attachments/assets/2fdb75fd-d13b-41fa-a156-6072bf7ba325" />
  
  
  Note: keep this terminal open and running. 
  
  
  -------------------------------------------------------------------- 
  
  Step 2 ΓÇö Open a second PowerShell window
  
  
  Run:
  curl.exe http://localhost:3003/health 
  
  <img width="489" height="36" alt="image" 
src="https://github.com/user-attachments/assets/93a6e988-fe41-4742-ab70-da7d44e126b6" />
  
  
  curl.exe http://localhost:3003/api/users 
  
  <img width="491" height="35" alt="image" 
src="https://github.com/user-attachments/assets/87f9b32d-0614-4d7a-9dab-2d521e4ed7af" />
  
  
  curl.exe http://localhost:3003/api/products 
  
  <img width="511" height="32" alt="image" 
src="https://github.com/user-attachments/assets/eee2e412-4824-4c8c-89f8-9c3494df602f" />
  
  
  curl.exe http://localhost:3003/api/orders 
  
  <img width="510" height="59" alt="image" 
src="https://github.com/user-attachments/assets/0c4f8c59-fc31-42d9-af3c-5b3b0c2e6746" />
  
  
  These validate Gateway and backend connectivity. 
  
  
  ---------------------------------- 
  
  Also Verify:
  
  Run: kubectl get pods -o wide 
  
  <img width="602" height="171" alt="image" 
src="https://github.com/user-attachments/assets/624fc02f-fc5f-4edb-940a-a6920a77784b" />
  
  ---------------------------------- 
  
  Run: kubectl get services 
  
  <img width="409" height="114" alt="image" 
src="https://github.com/user-attachments/assets/a2164e55-5f5c-4157-beee-5f9bbcc05797" /> 



## Kubernetes Deployment Verification

### Apply Kubernetes manifests
```powershell
kubectl apply -f .\submission\deployments\deployments.yaml
kubectl apply -f .\submission\services\services.yaml
```

### Verify Kubernetes resources
```powershell
kubectl get nodes
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl logs deployment/gateway-service
```
