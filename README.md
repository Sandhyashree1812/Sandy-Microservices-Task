HEAD

=======
# Sandy-Microservices-Task

## 1. Project Overview

This project demonstrates containerization and deployment of four Node.js microservices using Docker and Docker Compose.

The application consists of User, Product, Order, and Gateway Services. Each service runs independently in its own container, and the Gateway Service provides a single entry point to access the backend services.

### Objectives

- Develop and containerize four Node.js microservices.
- Create Dockerfiles for individual services.
- Configure Docker Compose.
- Establish communication between containers using a shared Docker bridge network.
- Implement an API Gateway.
- Test service endpoints and inter-service communication.
- Document the implementation and testing process.
>>>>>>> e1fcc4d (Improve microservices project documentation)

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
- /api/products → Product Service
- /api/orders → Order Service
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
   
1. Phase 1 — Understand the existing application
   Inspect the four microservices, endpoints, Dockerfiles, and dependencies.

2. Phase 2 — Environment setup
   Start Docker Desktop, install Minikube, and verify Kubernetes.
   
4. Phase 3 — Docker images
   Build images for all four services and load them into Minikube.
   
6. Phase 4 — Kubernetes Deployments
   Create deployment manifests with replicas, labels, resources, environment variables and probes.
   
8. Phase 5 — Kubernetes Services
   Create ClusterIP Services and establish internal DNS-based communication.
   
10. Phase 6 — Deploy and validate
   Apply YAML, inspect Pods, test health endpoints and gateway routes.

12. Phase 7 — Optional Ingress
   Configure external routing if time and environment permit.

14. Phase 8 — Documentation and submission
   README, screenshots, troubleshooting, and submission ZIP. 

-------------------------------------------------------------------------------- 

8. Final deliverable structure

   Kubernetes-Assessment/
│
├── Microservices/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── gateway-service/
│   └── docker-compose.yml
│
└── submission/
    ├── deployments/
    │   ├── user-deployment.yaml
    │   ├── product-deployment.yaml
    │   ├── order-deployment.yaml
    │   └── gateway-deployment.yaml
    │
    ├── services/
    │   ├── user-service.yaml
    │   ├── product-service.yaml
    │   ├── order-service.yaml
    │   └── gateway-service.yaml
    │
    ├── ingress/
    ├── screenshots/
    └── README.md


--------------------------------------------------------

Phase 1 — Inspect the application 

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

Phase 2 — Environment setup 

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

<img width="629" height="332" alt="image" src="https://github.com/user-attachments/assets/bfec2cb9-b3e0-4584-a1e7-32930867d754" />


------------------------------------------- 

Verify:
kubectl get nodes

<img width="491" height="56" alt="image" src="https://github.com/user-attachments/assets/f14698bb-414f-4e66-a9de-7a95be09ebab" />

-------------------------------------------- 

Notes:
our output confirms:
- Minikube v1.39.0 installed
- Kubernetes v1.37.0 running
- Node minikube is Ready
- kubectl is configured for your cluster
Expected node status: Ready.
We can now move to building the application images.

------------------------------------------ 

Phase 3 — Build Docker images 

================================================ 

Explanation: Each microservice is packaged into a Docker image so Kubernetes can run it as a container.


Step 1 — Build all four images

Run:
docker build -t user-service:1.0 ./user-service 


<img width="620" height="353" alt="image" src="https://github.com/user-attachments/assets/e0f41129-314a-4cba-83aa-3d46ae6d84a9" />


---------------------------------------------------- 

Run: docker build -t product-service:1.0 ./product-service


<img width="646" height="359" alt="image" src="https://github.com/user-attachments/assets/9e55c7ea-3b12-4d5f-add7-f4da787c3b3e" />


----------------------------------------------------------- 

Run: docker build -t order-service:1.0 ./order-service


<img width="629" height="355" alt="image" src="https://github.com/user-attachments/assets/284a38b3-de4a-4970-aa8a-5871ea5dbe7c" />



---------------------------------------------------------- 

Run: docker build -t gateway-service:1.0 ./gateway-service


<img width="639" height="359" alt="image" src="https://github.com/user-attachments/assets/1cde1848-75d2-4870-9769-85b49738353d" />



---------------------------------------------------- 

Step 2 — Load images into Minikube

Run:
minikube image load user-service:1.0
minikube image load product-service:1.0
minikube image load order-service:1.0
minikube image load gateway-service:1.0


<img width="565" height="88" alt="image" src="https://github.com/user-attachments/assets/dd59f6bf-3c3e-46ed-90a1-22da340b64d2" />


Notes: Why load? Kubernetes running inside Minikube must be able to access the images we built locally.

------------------------------------------------------ 


Step 3 — Verify
Run: 
minikube image ls

<img width="539" height="222" alt="image" src="https://github.com/user-attachments/assets/e96dff0b-c550-426d-9874-98100b9c27f7" />


We see all four service images.

---------------------------------------------------------- 

Note: All four Docker images built successfully and were loaded into Minikube. Phase 3 is complete.
Next, we'll create Kubernetes manifests and deploy the microservices.
------------------------------------------------------------ 

Phase 4 — Create Kubernetes manifests

============================================================= 

Explanation: Deployments tell Kubernetes how to run containers. Services provide stable internal networking and DNS.

We'll create two YAML files containing all four Deployments and all four ClusterIP Services. 

----------------------------------------------------------------- 

Step 1 — Create submission folders

Run:
cd C:\Users\sandy\Kubernetes-Assessment

Run:
New-Item -ItemType Directory -Force submission\deployments

<img width="584" height="142" alt="image" src="https://github.com/user-attachments/assets/7242d689-5947-40b1-b6ab-7657ff699cd7" />

Run:
New-Item -ItemType Directory -Force submission\services 

<img width="565" height="137" alt="image" src="https://github.com/user-attachments/assets/365790cf-a683-4924-b81c-8e47defbc13c" />


Run:
New-Item -ItemType Directory -Force submission\screenshots 


<img width="581" height="172" alt="image" src="https://github.com/user-attachments/assets/58ba4bd0-0f32-4dc3-b553-dc8dec89120c" />


--------------------------------------------------- 

Step 2 — Create Deployment manifest
Run this complete block:
 @'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: user-service:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 256Mi
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 20
---
HEAD
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
      - name: product-service
        image: product-service:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3001
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 256Mi
        readinessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 3001
          initialDelaySeconds: 10
          periodSeconds: 20
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
      - name: order-service
        image: order-service:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3002
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 256Mi
        readinessProbe:
          httpGet:
            path: /health
            port: 3002
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 3002
          initialDelaySeconds: 10
          periodSeconds: 20
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway-service
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gateway-service
  template:
    metadata:
      labels:
        app: gateway-service
    spec:
      containers:
      - name: gateway-service
        image: gateway-service:1.0
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3003
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 500m
            memory: 256Mi
        readinessProbe:
          httpGet:
            path: /health
            port: 3003
          initialDelaySeconds: 5
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 3003
          initialDelaySeconds: 10
          periodSeconds: 20
'@ | Set-Content .\submission\deployments\deployments.yaml  


<img width="505" height="208" alt="image" src="https://github.com/user-attachments/assets/7f8b05b5-c56a-4b7c-baec-bc037b47e55b" />


--------------------------------------------------------- 

Step 3 — Create Service manifest
Run this complete block:

@'
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
  - port: 3000
    targetPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  type: ClusterIP
  selector:
    app: product-service
  ports:
  - port: 3001
    targetPort: 3001
---
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
  - port: 3002
    targetPort: 3002
---
apiVersion: v1
kind: Service
metadata:
  name: gateway-service
spec:
  type: ClusterIP
  selector:
    app: gateway-service
  ports:
  - port: 3003
    targetPort: 3003
'@ | Set-Content .\submission\services\services.yaml



<img width="531" height="368" alt="image" src="https://github.com/user-attachments/assets/710867b7-bb88-42b3-8897-2e13ab84b85c" />


------------------------------------------------ 

Phase 5 — Deploy to Kubernetes 

================================ 


Run:
kubectl apply -f submission/services/ 

<img width="506" height="107" alt="image" src="https://github.com/user-attachments/assets/2d7e927b-d45f-4dc9-ab9a-695aae34c8fa" />

Run:
kubectl apply -f submission/deployments/ 

<img width="539" height="82" alt="image" src="https://github.com/user-attachments/assets/2ed2ebfd-1f0e-4f95-bc63-d5bab8960d89" /> 
=======

## 2. Architecture

```text
                 Client
                   |
                   v
           Gateway Service
             Port 3003
                   |
        +----------+----------+
        |          |          |
        v          v          v
   User Service Product     Order
    Port 3000    Service    Service
                 Port 3001  Port 3002
```

All services communicate over the Docker bridge network:

`microservices-network`

---

## 3. Technology Stack

- Node.js
- Express.js
- Docker
- Docker Compose
- Git
- GitHub
- PowerShell

---

## 4. Project Structure

```text
Sandy-Microservices-Task/
│
├── Microservices/
│   ├── gateway-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── order-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── product-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── user-service/
│   │   ├── Dockerfile
│   │   ├── app.js
│   │   └── package.json
│   │
│   ├── Screenshots/
│   └── docker-compose.yml
│
├── README.md
├── README-backup.md
├── LICENSE
└── .gitignore
```

---

## 5. Services and Endpoints

| Service | Port | Endpoint |
|---|---:|---|
| User Service | 3000 | `/users` |
| Product Service | 3001 | `/products` |
| Order Service | 3002 | `/orders` |
| Gateway Service | 3003 | `/health`, `/api/users`, `/api/products`, `/api/orders` |

### User Service

Base URL: `http://localhost:3000`

List users:

```bash
curl http://localhost:3000/users
```

Browser:

http://localhost:3000/users

### Product Service

Base URL: `http://localhost:3001`

List products:

```bash
curl http://localhost:3001/products
```

Browser:

http://localhost:3001/products

### Order Service

Base URL: `http://localhost:3002`

List orders:

```bash
curl http://localhost:3002/orders
```

Browser:

http://localhost:3002/orders

### Gateway Service

Base URL: `http://localhost:3003`

Health check:

```bash
curl http://localhost:3003/health
```

Users:

```bash
curl http://localhost:3003/api/users
```

Products:

```bash
curl http://localhost:3003/api/products
```

Orders:

```bash
curl http://localhost:3003/api/orders
```

---

## 6. Implementation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sandhyashree1812/Sandy-Microservices-Task.git
```

Navigate to the Microservices directory:

```bash
cd Sandy-Microservices-Task/Microservices
```

![Repository setup](https://github.com/user-attachments/assets/8d5ac6c5-448a-4bda-826a-86119480c7dd)

### Step 2: Create Dockerfiles

Each microservice contains its own Dockerfile.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE PORT_NUMBER

CMD ["node", "app.js"]
```

Replace `PORT_NUMBER` with the respective service port.

| Service | Port |
|---|---:|
| User | 3000 |
| Product | 3001 |
| Order | 3002 |
| Gateway | 3003 |

### Step 3: Configure Docker Compose

Create `docker-compose.yml` inside the Microservices directory.

```yaml
services:
  user-service:
    build: ./user-service
    ports:
      - "3000:3000"
    networks:
      - microservices-network

  product-service:
    build: ./product-service
    ports:
      - "3001:3001"
    networks:
      - microservices-network

  order-service:
    build: ./order-service
    ports:
      - "3002:3002"
    networks:
      - microservices-network

  gateway-service:
    build: ./gateway-service
    ports:
      - "3003:3003"
    depends_on:
      - user-service
      - product-service
      - order-service
    networks:
      - microservices-network

networks:
  microservices-network:
    driver: bridge
```

This configuration creates a shared network for communication between the services.

---

## 7. Build and Start the Application

Verify Docker installation:

```powershell
docker --version
```

Validate the Compose configuration:

```powershell
docker compose config
```

![Docker Compose configuration validation](https://github.com/user-attachments/assets/2eebfc69-6603-4913-837b-04b50380449d)

Build and start the services:

```powershell
docker compose up --build -d
```

![Docker Compose build](https://github.com/user-attachments/assets/32d675c0-4476-4b46-8a0d-b29b35e21d9b)

![Containers started](https://github.com/user-attachments/assets/ff2da45d-bc00-4b0f-a4e8-121b08e1fc88)

Check running containers:

```powershell
docker compose ps
```

![Running containers](https://github.com/user-attachments/assets/e29aec2f-2280-4dee-9279-b204ba6bdc84)

---

## 8. Gateway Testing

### Health Check

Open:

http://localhost:3003/health

![Gateway health check](https://github.com/user-attachments/assets/ba406ee0-63d1-4761-b06c-d47d80fc8be6)

### Retrieve Users

Open:

http://localhost:3003/api/users

![User API response](https://github.com/user-attachments/assets/874d13a7-9b94-4ad9-a57b-535d85a99e55)

### Retrieve Products

Open:

http://localhost:3003/api/products

![Product API response](https://github.com/user-attachments/assets/3975c83c-eb24-4288-8901-d958287a87e1)

### PowerShell API Testing

```powershell
Invoke-RestMethod http://localhost:3003/health

Invoke-RestMethod http://localhost:3003/api/users

Invoke-RestMethod http://localhost:3003/api/products
```
>>>>>>> e1fcc4d (Improve microservices project documentation)

![PowerShell API testing](https://github.com/user-attachments/assets/799b0808-5136-42c7-891b-9e2285d10498)

HEAD
------------------------------------------------------------------- 

Check:

Run:
kubectl get deployments 

<img width="476" height="82" alt="image" src="https://github.com/user-attachments/assets/9461fab3-bd70-4b55-9130-33d576116f95" />

--------------------------------- 

Run: 
kubectl get pods 
=======
---

## 9. Order Creation and Retrieval

### Step 1: Retrieve Existing Orders

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```

Initially, the orders endpoint returned an empty list.

### Step 2: Create a Test Order

Create a request body:

```powershell
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json
```

Send the POST request:

```powershell
Invoke-RestMethod `
    -Uri http://localhost:3003/api/orders `
    -Method Post `
    -ContentType "application/json" `
    -Body $body
```

![Order creation](https://github.com/user-attachments/assets/675323ae-c4ab-4da0-91d9-3c025cbacd46)
>>>>>>> e1fcc4d (Improve microservices project documentation)

### Step 3: Retrieve Orders

HEAD
<img width="455" height="83" alt="image" src="https://github.com/user-attachments/assets/04e834dd-da81-42b4-9c4b-34802fdcae1c" />
=======
```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```
>>>>>>> e1fcc4d (Improve microservices project documentation)

![Retrieved orders](https://github.com/user-attachments/assets/94f4f5fe-d45d-4a4c-9dbc-faefc6cf30aa)

HEAD
------------------------------- 

Run:
kubectl get services

<img width="505" height="109" alt="image" src="https://github.com/user-attachments/assets/3780dd59-d5be-47a1-a828-245083680b17" />
=======
---

## 10. Verify Containers

Run:

```powershell
docker compose ps
```

This verifies the container status and port mappings.

![Container verification](https://github.com/user-attachments/assets/6b357621-de63-4806-b4e5-1ad92459ff60)

Stop the application:

```powershell
docker compose down
```

---

## 11. GitHub Workflow

Check repository status:

```powershell
git status
```

![Git status](https://github.com/user-attachments/assets/8f29b11d-2bcd-4423-958c-704e6de3ced9)
>>>>>>> e1fcc4d (Improve microservices project documentation)

Stage and commit changes:

HEAD
Expected: four Deployments, four Pods showing Running (and eventually 1/1 Ready), and four ClusterIP Services.

---------------------------------- 

Run:
kubectl describe pods
=======
```powershell
git add .
git commit -m "Containerize microservices using Docker Compose"
```

![Git commit](https://github.com/user-attachments/assets/da94cac6-fd5d-4162-b288-4e349a2cc521)
>>>>>>> e1fcc4d (Improve microservices project documentation)

Push changes:

HEAD
<img width="611" height="422" alt="image" src="https://github.com/user-attachments/assets/14ffe0cf-acb3-4273-a266-8627aa962341" /> 

<img width="563" height="390" alt="image" src="https://github.com/user-attachments/assets/f84364ee-e4f4-4d90-99af-db2c9fdb0140" />

<img width="577" height="389" alt="image" src="https://github.com/user-attachments/assets/b460173f-f9df-4d64-bc58-0f6896af8ee6" /> 

<img width="569" height="403" alt="image" src="https://github.com/user-attachments/assets/1b7c4499-dd67-4e86-9219-cb15b9dbee7f" />

<img width="562" height="410" alt="image" src="https://github.com/user-attachments/assets/b9296bb4-d520-4b71-8ebd-a32e13b2a3ce" />

<img width="611" height="362" alt="image" src="https://github.com/user-attachments/assets/0e0ef311-7230-430f-8648-ab1c5f2c28e5" />

<img width="571" height="400" alt="image" src="https://github.com/user-attachments/assets/ba8bd0c1-b70d-4fbc-a44a-f8c7940c9c3b" />

<img width="571" height="416" alt="image" src="https://github.com/user-attachments/assets/ca457530-d8df-4b8a-b8ec-5854fb856293" />
=======
```powershell
git push origin main
```
>>>>>>> e1fcc4d (Improve microservices project documentation)

![Git push](https://github.com/user-attachments/assets/d3c62cae-1f04-4625-aaf2-3b9351de3d57)

HEAD
-------------------------------------------------------------------- 
=======
Verify:

```powershell
git status
```
>>>>>>> e1fcc4d (Improve microservices project documentation)

![Git repository status](https://github.com/user-attachments/assets/6cb19fd1-bf25-4f52-84b7-5847ac529d73)

HEAD
Phase 6 — Test the application 

============================================== 

Step 1 — Port-forward Gateway

test Gateway-to-service communication:

Open a second PowerShell window and run:

kubectl port-forward svc/gateway-service 3003:3003  


<img width="687" height="130" alt="image" src="https://github.com/user-attachments/assets/2fdb75fd-d13b-41fa-a156-6072bf7ba325" />


Note: keep this terminal open and running. 


-------------------------------------------------------------------- 

Step 2 — Open a second PowerShell window


Run:
curl.exe http://localhost:3003/health 

<img width="489" height="36" alt="image" src="https://github.com/user-attachments/assets/93a6e988-fe41-4742-ab70-da7d44e126b6" />


curl.exe http://localhost:3003/api/users 

<img width="491" height="35" alt="image" src="https://github.com/user-attachments/assets/87f9b32d-0614-4d7a-9dab-2d521e4ed7af" />


curl.exe http://localhost:3003/api/products 

<img width="511" height="32" alt="image" src="https://github.com/user-attachments/assets/eee2e412-4824-4c8c-89f8-9c3494df602f" />


curl.exe http://localhost:3003/api/orders 

<img width="510" height="59" alt="image" src="https://github.com/user-attachments/assets/0c4f8c59-fc31-42d9-af3c-5b3b0c2e6746" />


These validate Gateway and backend connectivity. 


---------------------------------- 

Also Verify:

Run: kubectl get pods -o wide 

<img width="602" height="171" alt="image" src="https://github.com/user-attachments/assets/624fc02f-fc5f-4edb-940a-a6920a77784b" />

---------------------------------- 

Run: kubectl get services 

<img width="409" height="114" alt="image" src="https://github.com/user-attachments/assets/a2164e55-5f5c-4157-beee-5f9bbcc05797" /> 

----------------------------- 

kubectl logs deployment/gateway-service

<img width="467" height="50" alt="image" src="https://github.com/user-attachments/assets/94294cbd-acb0-44cb-b291-6068e40af811" />

---------------------------------------

=======
---

## 12. Project Workflow

```text
Developer
   |
   v
Create Microservices
   |
   v
Create Dockerfiles
   |
   v
Configure Docker Compose
   |
   v
Build and Run Containers
   |
   v
Test APIs Through Gateway
   |
   v
Verify Service Communication
   |
   v
Capture Screenshots
   |
   v
Update README
   |
   v
Push Changes to GitHub
   |
   v
Submit Project
```

---

## 13. Current Project Status

### Completed

- Four Node.js microservices implemented.
- Individual Dockerfiles created.
- Docker Compose configuration created.
- Shared bridge network configured.
- Gateway routing implemented.
- Docker Compose configuration validated.
- Containers successfully launched during previous testing.
- Gateway health endpoint tested.
- User and Product API responses verified.
- Order creation and retrieval tested.
- Screenshots captured.
- GitHub repository updated.

### Current Environment Issue

Docker Desktop currently causes Windows to become unresponsive during startup.

Troubleshooting performed:

- Updated WSL.
- Confirmed Ubuntu distributions can execute commands.
- Configured WSL memory and processor limits.
- Restarted Windows.
- Attempted Docker Desktop startup.
- Observed complete system freeze and closed Docker Desktop.

Further Docker runtime validation is temporarily pending resolution of this local environment issue.

### Pending

- Resolve Docker Desktop startup instability.
- Revalidate all four services after recovery.
- Verify container health and service communication.
- Finalize submission.

---

## 14. Future Improvements

- Deploy the microservices to Kubernetes.
- Add health checks and resource limits.
- Implement monitoring and centralized logging.
- Improve service resilience and dependency handling.
- Explore automated CI/CD deployment.

---

## Repository

GitHub:

https://github.com/Sandhyashree1812/Sandy-Microservices-Task

---

**Project:** Microservices Containerization Using Docker and Docker Compose
>>>>>>> e1fcc4d (Improve microservices project documentation)
