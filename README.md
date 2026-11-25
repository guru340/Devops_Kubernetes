#  DevOps & Kubernetes

A hands-on repository for learning and implementing **DevOps practices, Kubernetes orchestration, container deployment, AWS integration, and cloud-native application management**.

This repository contains practical examples, Kubernetes configuration files, and application deployment exercises designed to understand how applications are deployed, exposed, configured, and managed in a containerized environment.

## 📌 Project Overview

The repository focuses on practical DevOps and Kubernetes concepts, including:

- Deploying applications using Kubernetes Deployments.
- Exposing applications through Kubernetes Services.
- Configuring application networking and Ingress resources.
- Managing application configuration using ConfigMaps and Secrets.
- Working with Spring Boot applications in a Kubernetes environment.
- Exploring AWS-related deployment configurations.
- Understanding multi-service application deployment.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Docker | Application containerization |
| AWS | Cloud infrastructure and deployment |
| Java | Backend application development |
| Spring Boot | Backend application framework |
| YAML | Kubernetes resource configuration |
| Git & GitHub | Version control and source management |

## 📂 Repository Structure

```text
Devops_Kubernetes/
│
├── .github/
│   └── workflows/              # GitHub Actions workflows
│
├── app.yaml                    # Kubernetes Deployment
├── service.yaml                # Kubernetes NodePort Service
│
├── app2-tax-calculator/
│   ├── spring/                 # Spring backend
│   └── tax-calculator-frontend/ # Frontend application
│
├── aws/
│   ├── Frontend/
│   ├── app.yaml
│   ├── ingress.yaml
│   ├── service-a/
│   └── service-b/
│
├── combine/
│   ├── app.yaml
│   ├── configmap.yaml
│   └── secret.yaml
│
└── springboot/
    └── hello-spring/
```

## ⚙️ Features & Implementations

### 1. Kubernetes Deployment

The `app.yaml` file demonstrates a Kubernetes Deployment configuration.

It includes:
- Deployment resource creation.
- Replica management.
- Pod selectors and labels.
- Container image configuration.
- Container port configuration.

The current configuration uses two replicas of an Nginx container.

### 2. Kubernetes Service

The `service.yaml` file demonstrates how to expose an application using a NodePort Service.

**Configuration details:**
- Service type: NodePort
- Service port: 80
- Target port: 80
- NodePort: 32000

### 3. AWS Deployment Configuration

The `aws/` directory contains Kubernetes manifests and application directories for AWS-related deployment experiments.

It includes:
- Application deployment configuration.
- Ingress configuration.
- Service-oriented application structure.
- Frontend directory.

### 4. ConfigMap and Secret Management

The `combine/` directory contains:

- `configmap.yaml` – Demonstrates external application configuration.
- `secret.yaml` – Demonstrates Kubernetes Secret resource configuration.
- `app.yaml` – Application deployment configuration.

These resources help separate application configuration from deployment definitions.

### 5. Spring Boot Applications

The repository includes Spring Boot application projects:

- `springboot/hello-spring`
- `app2-tax-calculator/spring`

These projects provide application-level examples for backend deployment and Kubernetes integration.

## 🚀 Getting Started

### Prerequisites

Install the following tools before running the examples:

- [Docker](https://www.docker.com/)
- [Kubernetes](https://kubernetes.io/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Minikube](https://minikube.sigs.k8s.io/docs/) or another Kubernetes cluster
- Java Development Kit (JDK)
- Maven (for Spring Boot applications)

### 1. Clone the Repository

```bash
git clone https://github.com/guru340/Devops_Kubernetes.git
```

### 2. Navigate to the Project

```bash
cd Devops_Kubernetes
```

### 3. Start Your Kubernetes Cluster

For a local Minikube setup:

```bash
minikube start
```

### 4. Apply Kubernetes Deployment

```bash
kubectl apply -f app.yaml
```

### 5. Create Kubernetes Service

```bash
kubectl apply -f service.yaml
```

### 6. Verify Kubernetes Resources

Check running pods:

```bash
kubectl get pods
```

Check deployments:

```bash
kubectl get deployments
```

Check services:

```bash
kubectl get services
```

### 7. Access the Application

For Minikube:

```bash
minikube service myapp
```

Alternatively, access the NodePort service using:

```text
http://<NODE-IP>:32000
```

## 📖 Learning Objectives

Through this repository, the following concepts can be explored:

- Fundamentals of DevOps and cloud-native development.
- Containerization and application deployment.
- Kubernetes architecture and resource management.
- Deployments, Pods, and Services.
- Kubernetes networking and Ingress.
- Configuration management with ConfigMaps and Secrets.
- Deploying Spring Boot applications.
- AWS deployment concepts.
- Managing application resources through YAML manifests.

## 🎯 Future Improvements

- Add Dockerfiles for application containerization.
- Implement CI/CD pipelines using GitHub Actions.
- Automate Kubernetes deployments.
- Integrate container image registries.
- Add monitoring and logging using Prometheus and Grafana.
- Implement Kubernetes autoscaling.
- Add Helm charts for application deployment.

## 🤝 Contributions

Contributions, suggestions, and improvements are welcome.

1. Fork this repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## 👨‍💻 Author

**Mayank Sangwani**

GitHub: [@guru340](https://github.com/guru340)

---

⭐ If you find this repository useful, consider giving it a star!
