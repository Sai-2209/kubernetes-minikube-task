# 🚀 Kubernetes Cluster Setup using Minikube

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue)
![Minikube](https://img.shields.io/badge/Minikube-Local%20Cluster-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Overview

This project demonstrates how to deploy and manage a containerized application locally using **Kubernetes** with **Minikube**.

An **NGINX** application is deployed using a Deployment YAML file and exposed using a NodePort Service. The deployment is then scaled dynamically to showcase Kubernetes orchestration capabilities.

---

## 🎯 Objective

- Set up a local Kubernetes cluster using Minikube
- Deploy an application using Deployment YAML
- Expose application using Service YAML
- Verify running pods and services
- Scale deployment dynamically
- Understand core Kubernetes concepts

---

## 🛠 Tech Stack

- Kubernetes
- Minikube
- kubectl
- Docker
- NGINX (Container Image)

---

## 📂 Project Structure

```bash
kubernetes-minikube-task/
│
├── deployment.yaml
├── service.yaml
├── screenshots/
│   ├── pods.png
│   ├── services.png
│   ├── scaled-pods.png
│
└── README.md
```

---

# ⚙️ Setup & Execution

## 1️⃣ Start Minikube

```bash
minikube start --driver=docker
```

Verify cluster:

```bash
kubectl get nodes
```

---

## 2️⃣ Deploy Application

Apply deployment:

```bash
kubectl apply -f deployment.yaml
```

Verify pods:

```bash
kubectl get pods
```

---

## 3️⃣ Expose Service

Apply service:

```bash
kubectl apply -f service.yaml
```

Verify services:

```bash
kubectl get services
```

Access application:

```bash
minikube service nginx-service
```

---

## 4️⃣ Scale Deployment

Increase replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=4
```

Verify scaling:

```bash
kubectl get pods
```

---

## 5️⃣ Inspect Deployment

```bash
kubectl describe deployment nginx-deployment
kubectl logs <pod-name>
```

---

# 📸 Screenshots

Screenshots included in `screenshots/` folder:

- `kubectl get pods`
- `kubectl get services`
- Scaled deployment output
- NGINX running in browser

---

# 🧠 Key Kubernetes Concepts

## 🔹 What is Kubernetes?

Kubernetes is an open-source container orchestration platform used to automate deployment, scaling, and management of containerized applications.

---

## 🔹 Kubelet

Kubelet is an agent running on each worker node that ensures containers are running inside pods as defined.

---

## 🔹 Pod

- Smallest deployable unit in Kubernetes
- Contains one or more containers
- Shares networking and storage

---

## 🔹 Deployment

- Manages ReplicaSets
- Maintains desired state
- Enables scaling & rolling updates

---

## 🔹 Service Types

| Type         | Description |
|--------------|------------|
| ClusterIP    | Internal communication within cluster |
| NodePort     | Exposes service on node IP |
| LoadBalancer | External load balancer (Cloud only) |

---

## 🔹 Namespace

Namespaces logically isolate resources within a Kubernetes cluster.

Example:

```bash
kubectl get pods --namespace=kube-system
```

---

## 🔹 ConfigMap

ConfigMaps store configuration data separately from container images.

---

## 🔹 Rolling Updates

Update container image without downtime:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.25
```

Kubernetes gradually replaces old pods with new ones.

---

# 📈 Outcome

✅ Successfully deployed NGINX on Kubernetes  
✅ Exposed service using NodePort  
✅ Scaled deployment dynamically  
✅ Understood Kubernetes architecture basics  
✅ Performed debugging using kubectl  

---

# 🚀 Future Enhancements

- Implement Horizontal Pod Autoscaler
- Use ConfigMaps & Secrets
- Deploy multi-container pod
- Add Ingress Controller
- Deploy full-stack application

---

# 🏁 Conclusion

This project demonstrates foundational Kubernetes skills including deployment, service exposure, scaling, and cluster interaction using Minikube.

It provides practical hands-on experience with container orchestration and prepares for DevOps/Cloud-based roles.

---

⭐ If you found this useful, feel free to star the repository.
