# Week 11 Containerization & Kubernetes Deployment Evidence

Fill out every field below after deploying `ccd-cloud-deployment` (3 replicas) on **minikube** and/or **AWS EKS**, testing self-healing, and cleaning up the cluster.

- **Student Name:** Nirdesh Neupane
- **Student ID:** 77576131
- **Cluster Type Used:** Local `kind` Kubernetes cluster (`v0.27.0`, node image `kindest/node:v1.32.2`, zero AWS EKS cost)
- **Container Image Built:** `ccd-k8s-app:v1` (loaded into `ccd-week11-control-plane` with `imagePullPolicy: IfNotPresent`)
- **Pods Running (`kubectl get pods`):**
  ```text
  NAME                                   READY   STATUS    RESTARTS   AGE   IP           NODE                       NOMINATED NODE   READINESS GATES
  ccd-cloud-deployment-b4cc46444-7ckf7   1/1     Running   0          7s    10.244.0.7   ccd-week11-control-plane   <none>           <none>
  ccd-cloud-deployment-b4cc46444-9bclf   1/1     Running   0          7s    10.244.0.5   ccd-week11-control-plane   <none>           <none>
  ccd-cloud-deployment-b4cc46444-dvtbk   1/1     Running   0          7s    10.244.0.6   ccd-week11-control-plane   <none>           <none>
  ```
- **Self-Healing Verified (`kubectl delete pod`):** Yes — deleted `ccd-cloud-deployment-b4cc46444-7ckf7`; Kubernetes immediately spawned replacement pod `ccd-cloud-deployment-b4cc46444-8lnhv` (`10.244.0.8`) alongside `9bclf` and `dvtbk` to maintain `3/3 Running`:
  ```text
  NAME                                   READY   STATUS    RESTARTS   AGE   IP           NODE                       NOMINATED NODE   READINESS GATES
  ccd-cloud-deployment-b4cc46444-8lnhv   1/1     Running   0          11s   10.244.0.8   ccd-week11-control-plane   <none>           <none>
  ccd-cloud-deployment-b4cc46444-9bclf   1/1     Running   0          22s   10.244.0.5   ccd-week11-control-plane   <none>           <none>
  ccd-cloud-deployment-b4cc46444-dvtbk   1/1     Running   0          22s   10.244.0.6   ccd-week11-control-plane   <none>           <none>
  ```
- **Cleanup Confirmed (`kind delete cluster`):** Yes (`Deleted nodes: ["ccd-week11-control-plane"]`, `Remaining kind clusters: No kind clusters found.`)

## Reflection & Observations
1. A standalone `docker run` container is a single imperative process with no automatic rescheduling, load balancing, or desired-state enforcement—if it stops or crashes, it stays down unless you restart it manually. A Kubernetes `Deployment` with `replicas: 3` continuously runs a reconciliation loop (via ReplicaSet) that guarantees 3 healthy pods exist across the cluster, handles rolling updates, enforces CPU/memory requests & limits, and pairs with a `Service` to route traffic across healthy replicas.
2. `livenessProbe` and `readinessProbe` both send `HTTP GET /health` to port `8000` (where FastAPI/Uvicorn returns `{"status":"ok","pod":"..."}`). The **livenessProbe** detects deadlocked or crashed processes and tells kubelet to restart the container, while the **readinessProbe** ensures the `Service` only routes user traffic to pods that have finished starting up and are healthy—preventing failed requests during deployments or restarts.
3. Testing via `kubectl port-forward svc/ccd-cloud-service 18080:80` initially served responses from pod hostname `ccd-cloud-deployment-b4cc46444-7ckf7` (`/` rendered `Served by Pod Hostname: ccd-cloud-deployment-b4cc46444-7ckf7`, `/health` and `/info` returned matching pod JSON). After deleting `ccd-cloud-deployment-b4cc46444-7ckf7`, Kubernetes automatically replaced it with a brand-new pod hostname `ccd-cloud-deployment-b4cc46444-8lnhv` (`10.244.0.8`) while keeping the other two replicas (`9bclf`, `dvtbk`) serving traffic without downtime.
4. Local `kind` / `minikube` runs Kubernetes inside Docker/VMs on a laptop for **free** with instant image loading (`kind load docker-image`), making it ideal for development, learning, and CI validation. Managed **AWS EKS** provides multi-AZ high availability, managed control-plane upgrades, IAM/VPC integration, and real cloud LoadBalancers, but charges ~$0.10/hour for the control plane plus EC2 worker nodes (not Free Tier eligible) and requires careful cluster teardown.
5. No AWS EKS cluster was created (zero AWS charges incurred). For the local `kind` cluster, I ran `kind delete cluster --name ccd-week11` and confirmed `kind get clusters` returned `No kind clusters found.`.
