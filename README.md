MERN Microservices Application Deployment on Azure Kubernetes Service (AKS)

GitHub Repository: https://github.com
Docker Hub Registry: https://docker.com
Live Application Endpoint: http://104.211.221

1. Architecture Overview

This project deploys a three-tier MERN microservices application onto Azure Kubernetes Service (AKS) using MongoDB Atlas as the managed cloud database:
• Frontend (mern-frontend): React single-page application served via Nginx, exposed externally through an Azure LoadBalancer service on port 80. Nginx also acts as a reverse proxy, routing /api/hello/ and /api/profile/ traffic internally to the backend microservices.
• Hello Microservice (hello-service): Node.js/Express REST API running on port 3001, exposed internally via a Kubernetes ClusterIP service.
• Profile Microservice (profile-service): Node.js/Express REST API running on port 3002, connected to MongoDB Atlas via a Kubernetes Secret (mongo-secret) and exposed internally via a ClusterIP service.

2. Step-by-Step Implementation & Verification


Step 1: Clone Source Code & Push to Personal GitHub Repository

The starter repository (UnpredictablePrashant/SampleMERNwithMicroservices) was cloned and pushed cleanly to a dedicated repository:
bash
git clone https://github.com
cd SampleMERNwithMicroservices
git remote remove origin
git remote add origin https://github.com
git branch -M main
git push -u origin main
Use code with caution.
[Insert Screenshot 1: GitHub repository showing the initial clean commit]

Step 2: Local Verification with MongoDB Atlas

Environment variables were configured locally for both backend services (PORT=3001 for helloService, and PORT=3002 + MONGO_URL pointing to MongoDB Atlas for profileService) and tested locally before containerization:
bash
# Terminal 1 - Hello Service
cd backend/helloService && npm install && node index.js

# Terminal 2 - Profile Service
cd backend/profileService && npm install && node index.js

# Terminal 3 - Frontend
cd frontend && npm install && npm start
Use code with caution.
[Insert Screenshot 2: Application running locally at http://localhost:3000]

Step 3: Containerization & Docker Hub Image Push

1. Frontend API Proxy Configuration: Updated frontend/src/components/Home.js to use relative paths (/api/hello/ and /api/profile/fetchUser) and configured frontend/nginx.conf to forward API requests to internal Kubernetes DNS names (http://hello-service:3001/ and http://profile-service:3002/).
2. Dockerfiles: Created production Dockerfiles for backend/helloService, backend/profileService, and multi-stage node:18-alpine + nginx:alpine for frontend.
3. Build & Push Images: Built all three images and pushed them to Docker Hub under pradnya4419:
bash
docker login
docker build -t pradnya4419/mern-hello:v1 ./backend/helloService
docker build -t pradnya4419/mern-profile:v1 ./backend/profileService
docker build -t pradnya4419/mern-frontend:v1 ./frontend

docker push pradnya4419/mern-hello:v1
docker push pradnya4419/mern-profile:v1
docker push pradnya4419/mern-frontend:v1
Use code with caution.
[Insert Screenshot 3: Docker Hub dashboard showing mern-hello:v1, mern-profile:v1, and mern-frontend:v1]

Step 4: Provision AKS Cluster & Deploy Kubernetes Manifests

1. AKS Cluster Creation: Provisioned mern-aks-cluster inside resource group mern-aks-rg via the Azure Portal.
2. Connect via Azure Cloud Shell & Verify Nodes:
bash
az aks get-credentials --resource-group mern-aks-rg --name mern-aks-cluster --overwrite-existing
kubectl get nodes
Use code with caution.
[Insert Screenshot 4: Azure Portal AKS cluster overview and kubectl get nodes output showing Ready nodes]
3. Apply Kubernetes Manifests (k8/):
	• k8/mongo_secrets.yaml: Stores the MongoDB Atlas connection string securely as an Opaque Kubernetes Secret.
	• k8/hello-service.yaml: Deployment (pradnya4419/mern-hello:v1) and internal ClusterIP Service on port 3001.
	• k8/profile-service.yaml: Deployment (pradnya4419/mern-profile:v1) injecting MONGO_URL from mongo-secret, plus internal ClusterIP Service on port 3002.
	• k8/frontend.yaml: Deployment (pradnya4419/mern-frontend:v1) and external LoadBalancer Service on port 80.
bash
git clone https://github.com
cd mern-aks-deployment
kubectl apply -f k8/
kubectl get pods,svc
Use code with caution.
[Insert Screenshot 5: kubectl get pods,svc output showing all pods 1/1 Running and External IP assigned]

Step 5: End-to-End Application Verification on AKS

Accessed the live application in the browser via the mern-frontend LoadBalancer External IP (http://104.211.221), confirming successful responses from hello-service and database reads/writes via profile-service and MongoDB Atlas.
[Insert Screenshot 6: Live MERN application running in the browser at 104.211.221]

3. Repository Structure

Show Code
Download diagram SVG
