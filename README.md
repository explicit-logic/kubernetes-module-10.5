# Module 10 - Container Orchestration with Kubernetes

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Deploy a Microservices Application on Kubernetes with Production & Security Best Practices

**Technologies used:** Kubernetes, Redis, Linux, DigitalOcean Managed Kubernetes

**Project Description:**

- Create Kubernetes manifests (Deployments and Services) for all microservices of an online shop application
- Deploy the full microservices stack to a DigitalOcean managed Kubernetes cluster

---

## Overview

This project is based on the [Google Cloud Microservices Demo](https://github.com/GoogleCloudPlatform/microservices-demo) — a cloud-native e-commerce application consisting of 11 microservices that communicate over gRPC.

![Microservices List](./images/microservices-list.png)

![Connection Graph](./images/connection-graph.png)

![Service Graph](./images/service-graph.png)

## Deployment Guide

### Step 1 — Create a Kubernetes Cluster on DigitalOcean

Provision a managed Kubernetes cluster through the DigitalOcean dashboard. Select the appropriate region, node size, and node count for your workload:

![Cluster Configuration](./images/cluster-config.png)

### Step 2 — Connect to the Cluster

Download the kubeconfig file from the DigitalOcean dashboard, then configure `kubectl` access:

```sh
# Restrict file permissions for security
chmod 400 k8s-id-kubeconfig.yaml

# Point kubectl to your cluster
export KUBECONFIG=k8s-id-kubeconfig.yaml
```

Verify the connection is working:

```sh
kubectl cluster-info
kubectl get nodes
```

You should see your cluster's control plane address and all worker nodes in a `Ready` state.

### Step 3 — Create a Namespace

Create a dedicated namespace to isolate the microservices workloads:

```sh
kubectl create ns microservices
```

### Step 4 — Deploy the Application

Apply the Kubernetes manifests to deploy all microservices:

```sh
kubectl apply -f config.yaml -n microservices
```

Wait for all pods to reach a `Running` state:

```sh
kubectl get pods -n microservices
```

![kubectl Console Output](./images/kubectl-console.png)

### Step 5 — Access the Application

1. Navigate to the **Droplets** section in DigitalOcean and copy any one of the node IP addresses:

   ![Droplets](./images/droplets.png)

2. Open the application in your browser at `http://<DROPLET-IP>:30007`

   ![Application Demo](./images/demo.gif)

