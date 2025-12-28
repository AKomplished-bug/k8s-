# Emergency Call Center - Kubernetes Deployment

AI-powered Emergency Call Center with Voice AI, ML Routing, and Real-time Dashboard.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Ingress (NGINX)                        │
│                  call-center.example.com                    │
└────────────┬────────────────────────────────────────────────┘
             │
     ┌───────┴──────────────────────────────┐
     │                                       │
┌────▼─────┐  ┌──────────┐  ┌──────────┐  ┌▼──────────┐
│  Admin   │  │  Voice   │  │    ML    │  │ Signaling │
│Dashboard │  │ Backend  │  │ Routing  │  │  Server   │
│(React/   │  │(Python/  │  │(Python/  │  │(Node.js)  │
│ Nginx)   │  │FastAPI)  │  │FastAPI)  │  │           │
└────┬─────┘  └────┬─────┘  └────┬─────┘  └───────────┘
     │             │               │
     └─────────────┴───────────────┘
                   │
            ┌──────▼───────┐
            │  PostgreSQL  │
            │  (StatefulSet│
            └──────────────┘
```

## 📁 Project Structure

```
emergency-call-center-k8s/
├── services/              # Microservices
│   ├── voice-backend/    # Main AI voice processing
│   ├── ml-routing/       # ML-based call routing
│   ├── signaling-server/ # WebRTC signaling
│   └── admin-dashboard/  # React admin UI
├── k8s/                  # Kubernetes manifests
│   ├── deployments/      # Deployment configs
│   ├── services/         # Service configs
│   ├── configmaps/       # Configuration
│   ├── secrets/          # Secrets (DO NOT commit real values!)
│   └── ingress/          # Ingress rules
├── database/             # Database schemas
├── docs/                 # Documentation
└── docker-compose.yml    # Local testing
```

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose
- Kubernetes cluster (minikube, kind, or cloud provider)
- kubectl configured
- (Optional) Helm for package management

### 1. Local Development with Docker Compose

```bash
# Copy environment variables
cp .env.example .env

# Edit .env with your API keys
nano .env

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

Access:
- Admin Dashboard: http://localhost
- Voice Backend API: http://localhost:8000
- ML Routing API: http://localhost:8002
- Signaling Server: http://localhost:3000

### 2. Kubernetes Deployment

#### Step 1: Build and Push Docker Images

```bash
# Build all images
cd services/voice-backend
docker build -t your-registry/voice-backend:v1.0 .

cd ../ml-routing
docker build -t your-registry/ml-routing:v1.0 .

cd ../signaling-server
docker build -t your-registry/signaling-server:v1.0 .

cd ../admin-dashboard
docker build -t your-registry/admin-dashboard:v1.0 .

# Push to registry
docker push your-registry/voice-backend:v1.0
docker push your-registry/ml-routing:v1.0
docker push your-registry/signaling-server:v1.0
docker push your-registry/admin-dashboard:v1.0
```

#### Step 2: Update Image References

Update the image names in `k8s/deployments/*.yaml` files to match your registry.

#### Step 3: Create Secrets

```bash
# Create namespace
kubectl apply -f k8s/namespace.yaml

# Create secrets (IMPORTANT: Use your actual API keys!)
kubectl create secret generic app-secrets \
  --from-literal=SARVAM_API_KEY=your-actual-key \
  --from-literal=GROQ_API_KEY=your-actual-key \
  --from-literal=DATABASE_USER=postgres \
  --from-literal=DATABASE_PASSWORD=your-secure-password \
  --from-literal=DATABASE_URL=postgresql://postgres:password@postgresql:5432/call_center_db \
  --namespace=emergency-call-center

# Verify secret
kubectl get secrets -n emergency-call-center
```

#### Step 4: Apply K8s Manifests

```bash
# Apply ConfigMaps
kubectl apply -f k8s/configmaps/

# Apply PostgreSQL
kubectl apply -f k8s/deployments/postgresql.yaml
kubectl apply -f k8s/services/postgresql-svc.yaml

# Wait for PostgreSQL to be ready
kubectl wait --for=condition=ready pod -l app=postgresql -n emergency-call-center --timeout=300s

# Apply backend services
kubectl apply -f k8s/deployments/voice-backend.yaml
kubectl apply -f k8s/deployments/ml-routing.yaml
kubectl apply -f k8s/deployments/signaling-server.yaml

# Apply frontend
kubectl apply -f k8s/deployments/admin-dashboard.yaml

# Apply all services
kubectl apply -f k8s/services/

# Apply ingress
kubectl apply -f k8s/ingress/
```

#### Step 5: Verify Deployment

```bash
# Check all pods
kubectl get pods -n emergency-call-center

# Check services
kubectl get svc -n emergency-call-center

# Check ingress
kubectl get ingress -n emergency-call-center

# View logs
kubectl logs -f deployment/voice-backend -n emergency-call-center
```

## 🔧 Configuration

### Environment Variables

Edit `k8s/configmaps/app-config.yaml` for non-sensitive config.
Edit `k8s/secrets/app-secrets.yaml` for sensitive data (API keys, passwords).

### Scaling

```bash
# Scale voice-backend to 5 replicas
kubectl scale deployment voice-backend --replicas=5 -n emergency-call-center

# Auto-scale based on CPU
kubectl autoscale deployment voice-backend --cpu-percent=70 --min=2 --max=10 -n emergency-call-center
```

## 🛠️ Troubleshooting

### View Logs
```bash
kubectl logs -f deployment/voice-backend -n emergency-call-center
```

### Check Pod Status
```bash
kubectl describe pod <pod-name> -n emergency-call-center
```

### Access Pod Shell
```bash
kubectl exec -it <pod-name> -n emergency-call-center -- /bin/sh
```

### Check Database Connection
```bash
kubectl exec -it postgresql-0 -n emergency-call-center -- psql -U postgres -d call_center_db
```

## 📊 Monitoring

Add Prometheus & Grafana for monitoring:

```bash
# Install Prometheus Operator
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

## 🔒 Security Best Practices

1. **Never commit secrets** - Use sealed-secrets or external secret managers
2. **Use RBAC** - Limit pod permissions
3. **Network Policies** - Restrict inter-pod communication
4. **Image Scanning** - Scan images for vulnerabilities
5. **TLS/SSL** - Enable HTTPS on ingress
6. **Resource Limits** - Set CPU/memory limits on all pods

## 📚 Learn More

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Docker Documentation](https://docs.docker.com/)
- [NGINX Ingress](https://kubernetes.github.io/ingress-nginx/)

## 🤝 Contributing

This project is set up for learning Kubernetes deployment. Experiment, break things, and learn!

## 📝 License

MIT License
