# Blue-Green Deployment with Kubernetes

A blue-green deployment demo using Docker and Kubernetes (Minikube), serving static HTML via Nginx.

## Project Structure

```
.
├── app-v1/blue.html        # Blue version app
├── app-v2/green.html       # Green version app
├── Dockerfile.blue         # Docker image for blue
├── Dockerfile.green        # Docker image for green
└── k8s/
    ├── blue-Deployment.yaml
    ├── green-deployment.yaml
    └── service.yaml        # NodePort service (port 30007)
```

## How It Works

- **Blue** (v1) and **Green** (v2) run as separate Kubernetes deployments simultaneously.
- The `demo-service` routes traffic to whichever version is set via the `version` label selector.
- Switching traffic = updating the service selector. No downtime.

## Setup

### 1. Build Docker Images

```bash
docker build -f Dockerfile.blue -t blue-app:v1 .
docker build -f Dockerfile.green -t green-app:v1 .
```

![image 1](<Screenshot 2026-04-21 at 1.01.05 PM.png>)

### 2. Deploy Both Versions

```bash
kubectl apply -f k8s/blue-Deployment.yaml
kubectl apply -f k8s/green-deployment.yaml
kubectl apply -f k8s/service.yaml
```
![image 2](<Screenshot 2026-04-21 at 12.46.55 PM-1.png>)

### 3. Access the App

```bash
minikube service demo-service
# or visit http://<node-ip>:30007
```

## Switch Traffic

**To Green:**
```bash
kubectl patch service demo-service -p '{"spec":{"selector":{"version":"green"}}}'
```
![alt text](image.png)
**To Blue:**
```bash
kubectl patch service demo-service -p '{"spec":{"selector":{"version":"blue"}}}'
```
![image 3](<Screenshot 2026-04-21 at 12.47.46 PM-1.png>)



## Rollback

Simply switch the service selector back to `blue`.

![alt text](<Screenshot 2026-04-21 at 12.47.17 PM-1.png>)


![alt text](<Screenshot 2026-04-21 at 12.46.32 PM-1.png>)