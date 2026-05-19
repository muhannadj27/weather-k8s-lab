# Weather App — Kubernetes Lab

A Node.js weather application using the OpenWeather API, containerized with Docker and deployed on Kubernetes (Docker Desktop).

## Project Structure

```
weather-k8s-lab/
├── app.js
├── package.json
├── Dockerfile
├── .dockerignore
├── .gitignore
├── public/
│   └── index.html
└── k8s/
    ├── secret.yaml
    ├── deployment.yaml
    └── service.yaml
```

## Run Locally

```bash
npm install
OPENWEATHER_API_KEY=60e92e83fe96f2ae8ff8db1db00bd2e5 node app.js
```

Open http://localhost:3000

## Build & Push Docker Image

```bash
docker build -t muhannadj27/weather-k8s-lab:latest .
docker login
docker push muhannadj27/weather-k8s-lab:latest
```

## Deploy to Kubernetes

Enable Kubernetes in Docker Desktop → Settings → Kubernetes → Enable Kubernetes

```bash
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
```

Open http://localhost:30080

## Useful Commands

```bash
kubectl get pods
kubectl get services
kubectl logs <pod-name>
kubectl scale deployment weather-app --replicas=3
kubectl delete -f k8s/
```
