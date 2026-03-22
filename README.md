# Deploy a Microservices Application on Kubernetes with Production & Security Best Practices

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

### Step 6 — Apply Production & Security Best Practices

The following hardening measures have been applied to all Deployments and Services in `config.yaml`:

| Best Practice | What Changed | Why |
|---|---|---|
| **Readiness & Liveness Probes** | Added gRPC/HTTP/TCP health checks to every container | Kubernetes can automatically restart unhealthy pods and avoid routing traffic to pods that aren't ready |
| **Resource Requests & Limits** | Set CPU and memory `requests` and `limits` on every container | Prevents any single pod from starving others and enables the scheduler to make informed placement decisions |
| **LoadBalancer Service** | Changed the `frontend` Service type from `NodePort` to `LoadBalancer` | Provides a stable external IP managed by the cloud provider instead of exposing raw node ports |
| **Multiple Replicas** | Set `replicas: 2` on every Deployment | Ensures high availability — the application stays up even if a pod or node goes down |

Re-apply the updated manifests:

```sh
kubectl apply -f config.yaml -n microservices
```

Verify the LoadBalancer was provisioned and an external IP was assigned:

```sh
kubectl get svc frontend -n microservices
```

![Load Balancer Service](./images/load-balancer.png)

Once the `EXTERNAL-IP` is available (this may take a minute on DigitalOcean), open it in your browser:

```sh
# Example
http://<EXTERNAL-IP>
```

![Application via External IP](./images/external-ip.png)

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp
