# Sandy-Microservices-Task

A four-service Node.js application demonstrating containerization with Docker Compose and deployment concepts using Kubernetes and Minikube.

## 1. Project Overview

The application separates functionality into independently running services. The Gateway provides a single client-facing entry point and forwards requests to the relevant backend service.

### Services

| Service | Port | Direct endpoint | Gateway endpoint |
|---|---:|---|---|
| User | 3000 | `/users` | `/api/users` |
| Product | 3001 | `/products` | `/api/products` |
| Order | 3002 | `/orders` | `/api/orders` |
| Gateway | 3003 | `/health` | Routes requests to backend services |

Each service also exposes `/health` according to the project notes.

## 2. Architecture

```text
                         Client
                           |
                           v
                    Gateway :3003
                    /     |     \
                   v      v      v
             User :3000 Product :3001 Order :3002
```

- **Docker Compose:** the services share the `microservices-network` bridge network and discover each other by service name.
- **Kubernetes:** Deployments manage the service Pods; ClusterIP Services provide stable internal networking and DNS. The Gateway is the entry point.

![Project architecture](https://github.com/user-attachments/assets/04f37aa4-c1d4-4fb1-ad4f-ce4c5f6f7d28)

![Architecture detail](https://github.com/user-attachments/assets/5b429177-b0d5-4600-8b75-10aa083a2c74)

## 3. Technology Stack

- Node.js and Express
- Docker and Docker Compose
- Kubernetes, Minikube and `kubectl`
- YAML manifests
- Git and GitHub
- PowerShell

## 4. Repository Layout

```text
Kubernetes-Assessment/
├── Microservices/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── gateway-service/
│   ├── Screenshots/
│   └── docker-compose.yml
├── submission/
│   ├── deployments/
│   ├── services/
│   ├── ingress/       # optional/if configured
│   ├── screenshots/
│   └── README.md
├── README.md
├── LICENSE
└── .gitignore
```

Each service directory contains its application files and Dockerfile (including `app.js` and `package.json`).

## 5. Docker Compose

Run these commands from the `Microservices` directory:

```powershell
cd C:\Users\sandy\Kubernetes-Assessment\Microservices
docker --version
docker compose config
docker compose up --build -d
docker compose ps
```

The Compose configuration builds the four services, publishes ports 3000–3003 and connects them to the shared `microservices-network`. The Gateway depends on the User, Product and Order services.

![Compose validation](https://github.com/user-attachments/assets/2eebfc69-6603-4913-837b-04b50380449d)

![Compose build](https://github.com/user-attachments/assets/32d675c0-4476-4b46-8a0d-b29b35e21d9b)

![Containers started](https://github.com/user-attachments/assets/ff2da45d-bc00-4b0f-a4e8-121b08e1fc88)

Check containers:

```powershell
docker compose ps
```

Stop the Compose application when finished:

```powershell
docker compose down
```

## 6. API Checks

With the Compose services running, use a browser or PowerShell:

```powershell
Invoke-RestMethod http://localhost:3003/health
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
Invoke-RestMethod http://localhost:3003/api/orders
```

Direct service URLs are also available at `http://localhost:3000/users`, `http://localhost:3001/products` and `http://localhost:3002/orders`.

### Create an order

```powershell
$body = @{ userId = 1; productId = 1 } | ConvertTo-Json
Invoke-RestMethod -Uri http://localhost:3003/api/orders -Method Post -ContentType "application/json" -Body $body
Invoke-RestMethod http://localhost:3003/api/orders
```

![Gateway health](https://github.com/user-attachments/assets/ba406ee0-63d1-4761-b06c-d47d80fc8be6)

![Users response](https://github.com/user-attachments/assets/874d13a7-9b94-4ad9-a57b-535d85a99e55)

![Products response](https://github.com/user-attachments/assets/3975c83c-eb24-4288-8901-d958287a87e1)

![Order creation](https://github.com/user-attachments/assets/675323ae-c4ab-4da0-91d9-3c025cbacd46)

![Order retrieval](https://github.com/user-attachments/assets/94f4f5fe-d45d-4a4c-9dbc-faefc6cf30aa)

## 7. Kubernetes with Minikube

Kubernetes is used to deploy and manage the same four microservices locally. The project uses Deployments, ClusterIP Services, resource requests/limits, readiness and liveness probes, and internal DNS-based service communication.

### Prerequisites and cluster

Ensure Docker Desktop is available, then verify/install Minikube and check the cluster:

```powershell
minikube version
kubectl version --client
minikube start --driver=docker
kubectl get nodes
```

Install Minikube if needed:

```powershell
winget install -e --id Kubernetes.minikube
```

![Minikube installation](https://github.com/user-attachments/assets/5c48156d-e3df-4b7e-81ef-aa50af1b9a72)

![Minikube start](https://github.com/user-attachments/assets/bfec2cb9-b3e0-4584-a1e7-32930867d754)

![Node Ready](https://github.com/user-attachments/assets/f14698bb-414f-4e66-a9de-7a95be09ebab)

### Build and load images

From the `Microservices` directory:

```powershell
docker build -t user-service:1.0 ./user-service
docker build -t product-service:1.0 ./product-service
docker build -t order-service:1.0 ./order-service
docker build -t gateway-service:1.0 ./gateway-service

minikube image load user-service:1.0
minikube image load product-service:1.0
minikube image load order-service:1.0
minikube image load gateway-service:1.0
minikube image ls
```

![Image loading](https://github.com/user-attachments/assets/dd59f6bf-3c3e-46ed-90a1-22da340b64d2)

### Apply manifests

From the repository root, the manifests are stored under `submission/`:

```powershell
kubectl apply -f submission/services/
kubectl apply -f submission/deployments/
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

The deployment manifests define one replica per service, image names/tags, container ports, `NODE_ENV=production`, resource requests/limits, and HTTP probes on `/health`. The service manifests define ClusterIP services selecting the matching `app` labels.

![Apply services](https://github.com/user-attachments/assets/2d7e927b-d45f-4dc9-ab9a-695aae34c8fa)

![Apply deployments](https://github.com/user-attachments/assets/2ed2ebfd-1f0e-4f95-bc63-d5bab8960d89)

### Test the Kubernetes Gateway

Start port-forwarding in one PowerShell window and leave it running:


Run: 
kubectl port-forward svc/gateway-service 3003:3003


<img width="530" height="42" alt="image" src="https://github.com/user-attachments/assets/261fe663-39a7-43df-b5a1-01255dfe0817" />

. In another powershell window:
Run:
Invoke-RestMethod http://localhost:3003/api/users


<img width="531" height="80" alt="image" src="https://github.com/user-attachments/assets/5bd922f6-fa91-4c76-b5c2-8222a8155f60" />

Run:
Invoke-RestMethod http://localhost:3003/api/products 

<img width="534" height="92" alt="image" src="https://github.com/user-attachments/assets/a20cc1ac-3894-46e5-b0bd-2648c30ff0ea" />

Run:
Invoke-RestMethod http://localhost:3003/api/orders 

<img width="539" height="40" alt="image" src="https://github.com/user-attachments/assets/4af4e1c8-07c6-4abe-ba4b-2d3c90a6d20b" />





Run:
curl.exe http://localhost:3003/health
curl.exe http://localhost:3003/api/users
curl.exe http://localhost:3003/api/products
curl.exe http://localhost:3003/api/orders
```

Inspect resources and Gateway logs:

```powershell
kubectl get pods -o wide
kubectl get services
kubectl logs deployment/gateway-service
kubectl describe pods
```

![Gateway port forward](https://github.com/user-attachments/assets/2fdb75fd-d13b-41fa-a156-6072bf7ba325)

![Kubernetes Gateway health test](https://github.com/user-attachments/assets/93a6e988-fe41-4742-ab70-da7d44e126b6)

![Kubernetes user endpoint](https://github.com/user-attachments/assets/87f9b32d-0614-4d7a-9dab-2d521e4ed7af)

![Kubernetes product endpoint](https://github.com/user-attachments/assets/eee2e412-4824-4c8c-89f8-9c3494df602f)

![Kubernetes order endpoint](https://github.com/user-attachments/assets/0c4f8c59-fc31-42d9-af3c-5b3b0c2e6746)



## 8. Kubernetes Concepts Used

| Concept | Role in this project |
|---|---|
| Pod | Runs the service container(s) |
| Deployment | Manages replicas and rollout/update behavior |
| ClusterIP Service | Stable internal endpoint and service discovery |
| Readiness probe | Determines when a container can receive traffic |
| Liveness probe | Detects a container that should be restarted |
| Resource requests | Declare scheduling resource needs |
| Resource limits | Bound container resource consumption |
| Ingress | Optional HTTP entry routing from outside the cluster |

## 9. Workflow Summary

1. Inspect the four existing services and their routes.
2. Prepare Docker and Minikube tooling.
3. Build the service images and make them available to Minikube.
4. Define Kubernetes Deployments and Services.
5. Apply manifests and inspect Pods/Services.
6. Test health and Gateway routes.
7. Capture evidence, update documentation and submit the repository.

## 10. Status and Known Environment Issue

### Previously completed/tested

- Four Node.js services and their Dockerfiles.
- Docker Compose configuration and shared bridge network.
- Gateway routing and API checks.
- Order creation and retrieval through the Gateway.
- Kubernetes manifests for Deployments and ClusterIP Services.
- Minikube cluster and deployment/test steps documented with screenshots.

### Environment caveat

Docker Desktop has previously caused the Windows system to become unresponsive during startup. WSL was updated and Ubuntu command execution verified; WSL resource limits were adjusted and a restart attempted. Runtime revalidation after resolving the Docker Desktop freeze remains advisable. Do not describe fresh validation as complete until it has been rerun successfully on the current machine.

## 11. GitHub

Repository: https://github.com/Sandhyashree1812/Sandy-Microservices-Task

Typical Git workflow:

```powershell
git status
git add README.md
git commit -m "Update project documentation"
git push origin main
```

## 12. Future Enhancements

- Configure and validate Ingress if required.
- Add monitoring and centralized logging.
- Improve resilience and dependency handling.
- Add automated CI/CD deployment.

---

**Project:** Microservices Containerization and Kubernetes Deployment
