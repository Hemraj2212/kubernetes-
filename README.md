📘 Kubernetes One-Shot Practice Repository
📌 Overview
This repository contains all Kubernetes YAML manifests required to deploy and manage applications inside a Kubernetes cluster.
It is designed for learning and practicing Kubernetes concepts such as:
Namespaces
Deployments
Services
RBAC (Role, RoleBinding, ServiceAccount)
HPA / VPA
Helm Charts
The cluster environment used for testing is Kind (Kubernetes in Docker).
📂 Repository Structure
k8s-oneshot/
│
├── apache/
│   ├── namespace.yml        
│   ├── deploy.yml         
│   ├── service.yml          
│   ├── hpa.yml              # Horizontal Pod Autoscaler
│   ├── vpa.yml              # Vertical Pod Autoscaler
│   ├── role.yml             # RBAC Role
│   ├── rolebinding.yml      # RBAC RoleBinding
│   ├── service-account.yml  # Service Account
│
├── helm/
│   ├── apache-helm/          # Custom Helm Chart
│   ├── note-js-app/          # Notes App Helm Chart
│   └── note-js-app-0.1.0.tgz
│
└── autoscaler/               # Autoscaling practice files
⚙️ Prerequisites
Make sure you have installed:
Docker
kubectl
Kind
Helm
