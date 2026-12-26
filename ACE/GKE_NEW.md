# Google Kubernetes Engine (GKE) – Complete Notes

**Google Cloud Associate Cloud Engineer (ACE) Certification**

These notes cover Kubernetes fundamentals, GKE architecture, deployment, networking, autoscaling, security, operations, troubleshooting, and hands-on labs using both Google Cloud Console and CLI.

---

# 1. What is GKE?

Google Kubernetes Engine (GKE) is a managed Kubernetes service provided by Google Cloud that allows you to deploy, manage, and scale containerized applications.

GKE automates several infrastructure management activities, including Kubernetes control plane management, cluster upgrades, node provisioning, monitoring, and scaling.

### Why do we need GKE?

Suppose an e-commerce application consists of multiple microservices.

- User Service
- Product Service
- Payment Service
- Order Service
- Notification Service

Each microservice runs inside a container.

When thousands of customers start accessing the application, we need a mechanism to manage these containers efficiently.

GKE provides the following capabilities.

| Requirement | GKE solution |
|---|---|
| Automatically restart failed containers | Self-healing |
| Handle increased traffic | Autoscaling |
| Distribute incoming traffic | Load balancing |
| Deploy application updates | Rolling updates |
| Revert faulty deployments | Rollback |
| Connect microservices | Service discovery |
| Manage application configuration | ConfigMaps |
| Manage sensitive configuration | Secrets |
| Maintain application availability | Replicas |

---

# 2. Docker vs Kubernetes vs GKE

| Feature | Docker | Kubernetes | GKE |
|---|---|---|---|
| Purpose | Build and run containers | Orchestrate containers | Managed Kubernetes |
| Container management | Yes | Yes | Yes |
| Automatic scaling | Limited standalone support | Yes | Yes |
| Self-healing | Restart policies | Yes | Yes |
| Infrastructure management | User | User in self-managed setups | Google and user |
| Control plane management | N/A | User in self-managed setups | Google |
| Cloud integration | Manual | Configurable | Native GCP integration |

### Application deployment lifecycle

```mermaid
flowchart TD
    A[Application Source Code] --> B[Dockerfile]
    B --> C[Container Image]
    C --> D[Artifact Registry]
    D --> E[GKE Cluster]
    E --> F[Pods]
    F --> G[Kubernetes Service]
    G --> H[Load Balancer]
    H --> I[End Users]
```

---

# 3. GKE Architecture

A Kubernetes cluster consists of two major components.

1. Control Plane
2. Worker Nodes

```mermaid
flowchart TB
    A[Administrator] --> B[kubectl or Console]

    subgraph CP[Control Plane]
        C[API Server]
        D[Scheduler]
        E[Controller Manager]
        F[etcd]
        C --- D
        C --- E
        C --- F
    end

    B --> C

    subgraph GKE[GKE Worker Infrastructure]
        subgraph N1[Worker Node 1]
            G[Kubelet]
            H[Pod 1]
            I[Pod 2]
        end

        subgraph N2[Worker Node 2]
            J[Kubelet]
            K[Pod 3]
            L[Pod 4]
        end
    end

    C --> G
    C --> J
```

## 3.1 Control Plane

The control plane manages the overall state of the Kubernetes cluster.

In GKE, Google manages the control plane.

### Control plane components

| Component | Responsibility |
|---|---|
| API Server | Receives and validates Kubernetes API requests |
| Scheduler | Determines which node should run a Pod |
| Controller Manager | Maintains the desired state |
| etcd | Stores cluster configuration and state |
| Cloud Controller Manager | Integrates Kubernetes with cloud infrastructure |

### Example

You request three replicas of an application.

```bash
kubectl create deployment nginx \
  --image=nginx \
  --replicas=3
```

Kubernetes performs the following operations.

1. API Server receives the request.
2. Deployment configuration is persisted in etcd.
3. Controllers create the required ReplicaSet and Pods.
4. Scheduler selects suitable worker nodes.
5. Kubelet starts the containers through the container runtime.
6. Controllers continuously monitor the desired replica count.

If one Pod is deleted, Kubernetes creates a replacement.

This is called **desired state reconciliation**.

---

## 3.2 Worker Nodes

A worker node is a Compute Engine virtual machine that runs Kubernetes workloads.

Each worker node contains the following components.

| Component | Responsibility |
|---|---|
| Kubelet | Ensures assigned Pods and containers are running |
| Container runtime | Executes containers using containerd |
| Networking components | Provide Pod and Service connectivity |
| Pods | Run application containers |

GKE networking can use kube-proxy or alternative implementations such as GKE Dataplane V2.

---

# 4. Important Kubernetes Objects

## 4.1 Cluster

A cluster is a collection of control plane resources and worker nodes that run containerized workloads.

Example:

- Production cluster
- Development cluster
- Testing cluster

```bash
gcloud container clusters list
```

---

## 4.2 Node

A node is a machine where Pods execute.

For example, a node might have the following configuration.

- Machine type — e2-standard-4
- CPU — 4 vCPUs
- Memory — 16 GB
- Boot disk — 100 GB

```bash
kubectl get nodes
```

```bash
kubectl describe node NODE_NAME
```

---

## 4.3 Pod

A Pod is the smallest deployable unit in Kubernetes.

A Pod can contain one or more containers that share networking and can share storage volumes.

```mermaid
flowchart TB
    subgraph NODE[Worker Node]
        subgraph POD[Pod]
            A[Application Container]
            B[Logging Sidecar]
            C[Shared Volume]
            A --- C
            B --- C
        end
    end
```

### Characteristics

- Each Pod normally receives its own IP address.
- Containers inside a Pod communicate using localhost.
- Pods are temporary resources.
- A replacement Pod can receive a different IP address.
- Multiple containers can share volumes.

### Create a Pod

```bash
kubectl run nginx-pod --image=nginx
```

### View Pods

```bash
kubectl get pods
```

### View detailed information

```bash
kubectl get pods -o wide
```

### Delete a Pod

```bash
kubectl delete pod nginx-pod
```

A standalone Pod deleted manually is not automatically recreated unless a controller manages it.

---

## 4.4 ReplicaSet

A ReplicaSet ensures that a specified number of Pod replicas are running.

Suppose we require three instances of a payment application.

```mermaid
flowchart TD
    A[ReplicaSet] --> B[Payment Pod 1]
    A --> C[Payment Pod 2]
    A --> D[Payment Pod 3]
```

If Pod 2 fails permanently, the ReplicaSet creates a replacement.

```bash
kubectl get replicasets
```

In production, ReplicaSets are generally managed through Deployments.

---

## 4.5 Deployment

A Deployment manages application replicas, updates, and rollbacks through ReplicaSets.

It is commonly used for stateless applications.

### Use cases

- Spring Boot applications
- Python APIs
- React applications
- Nginx web servers
- Node.js applications

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Explanation

| Property | Meaning |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata | Resource information |
| replicas | Desired number of Pods |
| selector | Identifies managed Pods |
| template | Configuration of new Pods |
| image | Container image |
| containerPort | Application listening port |

### Apply deployment

```bash
kubectl apply -f deployment.yaml
```

### Verify deployment

```bash
kubectl get deployments
```

```bash
kubectl get replicasets
```

```bash
kubectl get pods
```

### Manually scale deployment

```bash
kubectl scale deployment nginx-deployment \
  --replicas=5
```

---

# 5. GKE Autopilot vs Standard

GKE provides two primary cluster operating modes.

1. Autopilot
2. Standard

## 5.1 GKE Autopilot

Autopilot is a GKE operating mode in which Google manages the underlying node infrastructure, provisioning, scaling, and many security configurations.

Developers primarily define their application requirements through Kubernetes manifests.

### Example

An application requires the following resources.

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
```

GKE automatically provisions suitable infrastructure for the workload, subject to supported configurations and resource minimums.

### Advantages

- Reduced infrastructure management
- Automatic node provisioning
- Built-in security defaults
- Automatic infrastructure scaling
- Lower operational overhead

### Limitations

- Restricted access to underlying nodes
- Restrictions on privileged workloads
- Less flexibility over infrastructure configuration

---

## 5.2 GKE Standard

Standard mode provides greater control over cluster infrastructure.

Administrators can configure:

- Machine types
- Node pools
- Boot disk sizes
- GPU nodes
- Spot VMs
- Node autoscaling
- Node labels and taints
- Infrastructure configurations

### Comparison

| Feature | Autopilot | Standard |
|---|---|---|
| Control plane | Google-managed | Google-managed |
| Worker node management | Google | User-configurable |
| Node pool management | Automatic | Manual or automated |
| Machine configuration | Workload-driven | Granular control |
| Node SSH | Restricted | Available when configured |
| Cluster type | Regional | Regional or zonal |
| Infrastructure scaling | Automatic | Configurable |
| Billing | Generally Pod-based, with exceptions | Generally node-based |
| Operational complexity | Low | Higher |
| Best suited for | General application workloads | Specialized infrastructure requirements |

Modern Standard clusters can also run supported Autopilot workloads using ComputeClasses. Google recommends Autopilot for most workloads that do not require granular infrastructure control. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/choose-cluster-mode?utm_source=chatgpt.com)

**ACE exam tip**

- Minimum operational overhead → Autopilot
- Custom node pools and infrastructure control → Standard

[Official documentation – GKE operating modes](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/choose-cluster-mode)

---

# 6. Types of GKE Clusters

## 6.1 Zonal Cluster

A zonal cluster has its control plane in a single availability zone.

Worker nodes can run in one or multiple zones.

```mermaid
flowchart TB
    subgraph R[asia-south1]
        subgraph Z[asia-south1-a]
            A[Control Plane]
            B[Node 1]
            C[Node 2]
            A --> B
            A --> C
        end
    end
```

### Use cases

- Development environments
- Testing environments
- Learning Kubernetes
- Cost-sensitive workloads with lower availability requirements

If the control plane's zone becomes unavailable, existing workloads in healthy zones may continue running, but cluster management operations can be disrupted.

---

## 6.2 Regional Cluster

A regional cluster replicates its control plane across multiple zones within a region.

```mermaid
flowchart TB
    subgraph REGION[asia-south1]
        subgraph ZA[Zone A]
            A[Control Plane Replica]
            B[Worker Node]
        end

        subgraph ZB[Zone B]
            C[Control Plane Replica]
            D[Worker Node]
        end

        subgraph ZC[Zone C]
            E[Control Plane Replica]
            F[Worker Node]
        end

        A --- C
        C --- E
    end
```

### Advantages

- Higher control plane availability
- Protection against individual zone failures
- Suitable for production workloads
- Multi-zone workload distribution

### Zonal vs Regional

| Feature | Zonal | Regional |
|---|---|---|
| Control plane location | Single zone | Multiple zones |
| Control plane availability | Lower | Higher |
| Worker node distribution | Single or multiple zones | Configurable across zones |
| Typical infrastructure cost | Lower | Can be higher |
| Production suitability | Depends on availability needs | Generally preferred |
| Autopilot support | No | Yes |

Regional clusters improve control plane availability. Application availability also depends on replica distribution, storage, and dependencies. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/configuration-overview?utm_source=chatgpt.com)

**Important interview question**

What happens if you create a regional Standard cluster with three node locations and specify three nodes per zone?

Total worker nodes = 3 × 3 = **9 nodes**.

---

## 6.3 Private Cluster

A private-node GKE cluster runs worker nodes without external IP addresses.

Private nodes communicate using internal IP addresses.

```mermaid
flowchart TD
    A[Administrator] --> B[Control Plane Endpoint]
    B --> C[Private GKE Nodes]
    C --> D[Private Google Access]
    D --> E[Google APIs]
    C --> F[Cloud NAT]
    F --> G[Internet]
```

### Use cases

- Banking applications
- Healthcare applications
- Internal enterprise applications
- Security-sensitive workloads

### Important concepts

| Component | Purpose |
|---|---|
| Private nodes | Prevent direct external IP assignment |
| Private control plane endpoint | Enables private API server connectivity |
| Authorized networks | Restrict permitted control plane client networks |
| Cloud NAT | Provides outbound internet connectivity |
| Private Google Access | Allows access to supported Google APIs |
| VPC | Provides network isolation and connectivity |

Private nodes and control plane endpoint exposure are independently configurable.

A cluster with private nodes can still expose applications through a public load balancer.

[Official documentation – GKE network isolation](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/network-isolation)

---

# 7. Node Pools

A node pool is a group of worker nodes within a GKE cluster that share a common configuration.

For example, an e-commerce application might require different machine configurations for different workloads.

```mermaid
flowchart TD
    A[GKE Standard Cluster]
    A --> B[General Node Pool]
    A --> C[Memory Optimized Pool]
    A --> D[GPU Pool]
    A --> E[Spot Pool]

    B --> F[Web Applications]
    C --> G[Data Processing]
    D --> H[Machine Learning]
    E --> I[Batch Jobs]
```

### Example configuration

| Node Pool | Machine type | Workload |
|---|---|---|
| frontend-pool | e2-medium | Frontend |
| backend-pool | e2-standard-4 | Backend APIs |
| memory-pool | n2-highmem-4 | Memory-intensive applications |
| gpu-pool | GPU-enabled nodes | Machine learning |
| spot-pool | Spot VMs | Fault-tolerant batch processing |

### Why use multiple node pools?

- Workload isolation
- Cost optimization
- Different hardware requirements
- Independent scaling
- Separate upgrade schedules
- Specialized workload placement

### Node selector example

```yaml
spec:
  containers:
    - name: nginx
      image: nginx

  nodeSelector:
    cloud.google.com/gke-nodepool: backend-pool
```

This configuration schedules the Pod only on nodes belonging to `backend-pool`.

[Official documentation – Node pools](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/node-pools)

---

# 8. Kubernetes Networking

## 8.1 Service

A Kubernetes Service provides a stable network endpoint for accessing a collection of Pods.

### Why is a Service required?

Suppose a payment application is running on three Pods.

| Pod | IP address |
|---|---|
| payment-1 | 10.20.0.5 |
| payment-2 | 10.20.0.6 |
| payment-3 | 10.20.0.7 |

If payment-2 is replaced, its replacement might receive a different IP address.

Applications should therefore communicate through a stable Service endpoint.

```mermaid
flowchart TD
    A[Order Application] --> B[Payment Service]
    B --> C[Payment Pod 1]
    B --> D[Payment Pod 2]
    B --> E[Payment Pod 3]
```

---

## 8.2 Types of Kubernetes Services

| Service type | Accessibility | Use case |
|---|---|---|
| ClusterIP | Inside cluster | Internal microservices |
| NodePort | Node IP and allocated port, subject to connectivity | Testing or specialized access |
| LoadBalancer | Cloud load balancer | External or internal applications |
| ExternalName | DNS alias | External service reference |

### ClusterIP

ClusterIP is the default Kubernetes Service type.

```bash
kubectl expose deployment nginx-deployment \
  --type=ClusterIP \
  --port=80 \
  --target-port=80
```

Example internal communication:

```text
http://nginx-deployment.default.svc.cluster.local
```

### NodePort

Exposes the application through a port on eligible worker nodes.

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

Default NodePort range:

```text
30000–32767
```

### LoadBalancer

GKE provisions a Google Cloud load balancer to expose the application.

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-public \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80
```

```bash
kubectl get services
```

By default, this creates an externally accessible load balancer. Internal load balancers can also be configured.

---

## 8.3 Ingress

Ingress provides HTTP and HTTPS routing to Kubernetes Services.

It allows multiple applications to share a load balancer.

```mermaid
flowchart TD
    A[Internet] --> B[Application Load Balancer]
    B --> C[Ingress Rules]
    C --> D["/products"]
    C --> E["/orders"]
    C --> F["/payments"]
    D --> G[Product Service]
    E --> H[Order Service]
    F --> I[Payment Service]
```

### LoadBalancer Service vs Ingress

| Feature | LoadBalancer Service | Ingress |
|---|---|---|
| Typical network layer | Layer 4 | Layer 7 |
| TCP/UDP | Supported | Primarily HTTP/HTTPS |
| Path-based routing | No | Yes |
| Host-based routing | No | Yes |
| Multiple backend Services | Usually one per Service | Supported |
| TLS termination | Depends on implementation | Supported |

### Gateway API

Gateway API provides advanced traffic management capabilities, including:

- Weighted traffic distribution
- Header-based routing
- HTTP routing
- Canary deployments
- Separation of infrastructure and application responsibilities

[Official documentation – GKE networking](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/network-overview)

---

# 9. Kubernetes Workload Types

## 9.1 Stateless Applications

Stateless applications do not depend on persistent local application state between requests.

Examples:

- REST APIs
- Web servers
- Authentication APIs using external session storage
- Frontend applications

Typically managed using a **Deployment**.

---

## 9.2 StatefulSet

A StatefulSet manages applications requiring stable identities and persistent storage.

Examples:

- Kafka
- Elasticsearch
- Cassandra
- Database clusters

### Characteristics

- Stable Pod names
- Stable network identities with appropriate Service configuration
- Persistent storage association
- Ordered deployment and termination by default

Example Pod names:

```text
mysql-0
mysql-1
mysql-2
```

### Deployment vs StatefulSet

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod identity | Interchangeable | Stable |
| Pod naming | Generated suffix | Ordered index |
| Storage identity | Configurable | Per-Pod persistent storage supported |
| Scaling | Interchangeable replicas | Ordered by default |
| Use case | Web applications | Stateful applications |

---

## 9.3 DaemonSet

A DaemonSet ensures that a copy of a Pod runs on every eligible node.

### Use cases

- Log collection agents
- Monitoring agents
- Network agents
- Security agents

```bash
kubectl get daemonsets -A
```

---

## 9.4 Job

A Job executes a task until it completes successfully according to its configuration.

Examples:

- Database migration
- Report generation
- Batch processing

```bash
kubectl create job sample-job \
  --image=busybox \
  -- echo "Processing completed"
```

## 9.5 CronJob

A CronJob creates Jobs according to a schedule.

Example — execute every day at midnight.

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: daily-report

spec:
  schedule: "0 0 * * *"

  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: report
              image: busybox
              command:
                - sh
                - -c
                - echo "Generating daily report"

          restartPolicy: OnFailure
```

### Quick revision

| Requirement | Kubernetes object |
|---|---|
| Run a web application | Deployment |
| Run a distributed database | StatefulSet |
| Run monitoring agents on nodes | DaemonSet |
| Execute one-time processing | Job |
| Execute scheduled processing | CronJob |
| Maintain a replica count | ReplicaSet |
| Provide stable network access | Service |

---

# 10. Resource Requests and Limits

Kubernetes allows you to configure CPU and memory requirements for containers.

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"

  limits:
    cpu: "500m"
    memory: "512Mi"
```

## Requests

Requests represent the resources Kubernetes uses when making scheduling decisions.

## Limits

Limits define the maximum resource consumption allowed through configured enforcement mechanisms.

| Value | Meaning |
|---|---|
| 100m CPU | 0.1 CPU |
| 250m CPU | 0.25 CPU |
| 500m CPU | 0.5 CPU |
| 1000m CPU | 1 CPU |
| 1024Mi | 1 GiB |
| 2Gi | 2 GiB |

### What happens when limits are exceeded?

- CPU limit exceeded → CPU throttling.
- Memory limit exceeded → Container may be terminated with `OOMKilled`.

Autopilot can adjust resource requests to comply with supported minimums and CPU-to-memory ratios.

---

# 11. Autoscaling in GKE

This is one of the most important topics for the ACE exam.

GKE provides three major autoscaling mechanisms.

```mermaid
flowchart TD
    A[GKE Autoscaling]
    A --> B[Horizontal Pod Autoscaler]
    A --> C[Vertical Pod Autoscaler]
    A --> D[Cluster Autoscaler]
    B --> E[Changes Pod Count]
    C --> F[Changes Resource Requests]
    D --> G[Changes Node Count]
```

## 11.1 Horizontal Pod Autoscaler — HPA

HPA automatically increases or decreases the number of Pod replicas based on metrics.

Supported metrics include:

- CPU utilization
- Memory utilization
- Custom application metrics
- External metrics

### Real-world example

An e-commerce application receives high traffic during a festival sale.

| Time | Illustrative CPU utilization | Pods |
|---|---:|---:|
| 9 AM | 30% | 2 |
| 11 AM | 80% | 4 |
| 1 PM | 95% | 8 |
| 4 PM | 65% | 10 |
| 9 PM | 20% | 2 |

HPA adjusts the replica count based on workload demand.

### Create HPA

```bash
kubectl autoscale deployment nginx-deployment \
  --cpu-percent=60 \
  --min=2 \
  --max=10
```

CPU utilization-based HPA requires appropriate CPU requests.

```bash
kubectl get hpa
```

```bash
kubectl describe hpa nginx-deployment
```

### HPA calculation

\[
DesiredReplicas =
\left\lceil
CurrentReplicas \times
\frac{CurrentMetric}{TargetMetric}
\right\rceil
\]

Example:

- Current Pods — 4
- Current CPU utilization — 90%
- Target CPU utilization — 60%

\[
4 \times \frac{90}{60}=6
\]

The calculated desired replica count is six, subject to scaling policies, metric availability and stabilization rules.

---

## 11.2 Vertical Pod Autoscaler — VPA

VPA analyzes application resource usage and recommends or automatically adjusts CPU and memory requests.

| Resource | Before | After |
|---|---:|---:|
| CPU | 250m | 750m |
| Memory | 256Mi | 1Gi |
| Pod count | 3 | 3 |

### Use cases

- Applications with unpredictable memory requirements
- Resource optimization
- Applications that cannot easily scale horizontally
- Identifying overprovisioned workloads

Depending on configuration, applying VPA recommendations may require Pod recreation.

Avoid configuring HPA and VPA to independently control the same CPU or memory utilization signals.

---

## 11.3 Cluster Autoscaler

Cluster Autoscaler adjusts the number of worker nodes based on resource requirements and scheduling needs.

### Example

A cluster contains two worker nodes.

Each node can accommodate four application Pods.

Total capacity = eight Pods.

HPA increases the required number of Pods to twelve.

Four Pods cannot be scheduled due to insufficient resources.

Cluster Autoscaler provisions additional eligible node capacity.

```mermaid
flowchart TD
    A[Application Traffic Increases]
    A --> B[HPA Creates More Pods]
    B --> C[Insufficient Node Resources]
    C --> D[Pods Remain Pending]
    D --> E[Cluster Autoscaler Adds Nodes]
    E --> F[Pending Pods Scheduled]
```

Cluster Autoscaler primarily considers Pod resource requests and scheduling constraints. High node CPU utilization alone does not necessarily trigger scaling. Autopilot handles node provisioning automatically. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler?utm_source=chatgpt.com)

### Autoscaling comparison

| Feature | HPA | VPA | Cluster Autoscaler |
|---|---|---|---|
| Changes Pod count | Yes | No | No |
| Changes resource requests | No | Yes | No |
| Changes node count | No | No | Yes |
| Main trigger | Workload metrics | Resource usage | Scheduling and capacity |
| Example | 2 to 10 Pods | 1 GB to 4 GB | 2 to 5 nodes |

---

# 12. Storage in GKE

Containers have temporary writable storage. Data stored only inside a container can be lost when it is recreated.

Persistent storage addresses this problem.

## 12.1 Persistent Volume — PV

A PersistentVolume is a Kubernetes resource representing storage available to the cluster.

## 12.2 Persistent Volume Claim — PVC

A PersistentVolumeClaim is a request for storage made by an application.

## 12.3 StorageClass

A StorageClass defines how storage should be dynamically provisioned.

```mermaid
flowchart TD
    A[Application Pod] --> B[Persistent Volume Claim]
    B --> C[StorageClass]
    C --> D[CSI Driver]
    D --> E[Persistent Volume]
    E --> F[Google Cloud Storage Resource]
```

### GKE storage options

| Storage | Use case |
|---|---|
| Persistent Disk | Persistent block storage |
| Regional Persistent Disk | Replicated block storage across zones |
| Hyperdisk | High-performance block storage |
| Filestore | Shared NFS file storage |
| Cloud Storage FUSE | Object storage access through filesystem interface |
| emptyDir | Temporary Pod-level storage |

### PVC example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: app-storage

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: standard-rwo

  resources:
    requests:
      storage: 10Gi
```

Verify that the specified StorageClass exists before applying.

```bash
kubectl get storageclass
```

```bash
kubectl apply -f pvc.yaml
```

```bash
kubectl get pvc
```

```bash
kubectl get pv
```

---

# 13. ConfigMaps and Secrets

## ConfigMap

A ConfigMap stores non-sensitive application configuration.

Examples:

- Application environment
- API endpoint
- Database hostname
- Logging level

```bash
kubectl create configmap app-config \
  --from-literal=ENV=production \
  --from-literal=LOG_LEVEL=INFO
```

```bash
kubectl get configmaps
```

## Secret

A Kubernetes Secret stores sensitive configuration.

Examples:

- Passwords
- API tokens
- Certificates

```bash
kubectl create secret generic app-secret \
  --from-file=password=./password.txt
```

Use a protected local file containing a dummy password for practice.

```bash
kubectl get secrets
```

### ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Non-sensitive information | Sensitive information |
| Application configuration | Credentials and tokens |
| Environment settings | Passwords |
| Normal configuration handling | Additional access controls required |

Base64 encoding is reversible and provides no encryption by itself. For production workloads, consider Secret Manager integration and least-privilege access.

---

# 14. GKE Security

## 14.1 IAM

Google Cloud IAM controls access to Google Cloud resources and GKE operations.

| IAM role | Purpose |
|---|---|
| `roles/container.admin` | Broad GKE administrative access |
| `roles/container.clusterAdmin` | Cluster infrastructure administration |
| `roles/container.developer` | Kubernetes workload management |
| `roles/container.viewer` | Read-only access |
| `roles/container.clusterViewer` | View and connect to clusters with permitted access |

## 14.2 Kubernetes RBAC

Role-Based Access Control manages permissions within Kubernetes.

| Object | Purpose |
|---|---|
| Role | Namespace-level permissions |
| ClusterRole | Cluster-wide or reusable permissions |
| RoleBinding | Assign permissions within a namespace |
| ClusterRoleBinding | Assign cluster-wide permissions |

### Example

A developer should access the development namespace but should have no access to production.

This can be implemented using namespace-specific RBAC RoleBindings, while ensuring broader IAM or RBAC grants do not provide additional access.

---

## 14.3 Workload Identity Federation for GKE

Workload Identity Federation for GKE allows Kubernetes workloads to securely access Google Cloud services using workload identities and short-lived credentials.

### Real-world scenario

A Spring Boot application running inside GKE needs to read files from a Cloud Storage bucket.

```mermaid
flowchart TD
    A[Spring Boot Pod]
    A --> B[Kubernetes Service Account]
    B --> C[Workload Identity Federation]
    C --> D[Google Cloud IAM]
    D --> E[Cloud Storage Bucket]
```

### Advantages

- Avoids distributing long-lived service account keys
- Provides workload-specific permissions
- Supports least privilege
- Simplifies credential management
- Reduces credential leakage risks

Workload Identity Federation is enabled by default in Autopilot clusters and can be configured in Standard clusters. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity?utm_source=chatgpt.com)

**ACE exam tip**

If a question asks how a GKE application should securely access BigQuery, Cloud Storage or another Google Cloud service without downloading service account keys, choose **Workload Identity Federation for GKE**.

---

# 15. Deployment Strategies

## 15.1 Rolling Update

Gradually replaces old application Pods with updated Pods.

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.28
```

```bash
kubectl rollout status deployment/nginx-deployment
```

### Rolling update configuration

```yaml
strategy:
  type: RollingUpdate

  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

| Property | Meaning |
|---|---|
| maxUnavailable | Maximum unavailable replicas during an update |
| maxSurge | Additional replicas permitted during an update |

## 15.2 Rollback

Restores a previous deployment revision.

```bash
kubectl rollout history deployment/nginx-deployment
```

```bash
kubectl rollout undo deployment/nginx-deployment
```

## 15.3 Blue-Green Deployment

Maintains two environments.

- Blue — Current production version
- Green — New application version

Once testing is completed, traffic is switched to Green.

## 15.4 Canary Deployment

Gradually shifts traffic to a new application version.

```mermaid
flowchart TD
    A[Incoming Traffic] --> B[Gateway]
    B -->|90%| C[Application V1]
    B -->|10%| D[Application V2]
```

Weighted routing can be configured using supported GKE Gateway API resources.

| Strategy | Advantage |
|---|---|
| Rolling update | Gradual replacement |
| Blue-Green | Fast environment switching |
| Canary | Controlled production validation |
| Recreate | Simple replacement with possible downtime |

---

# 16. Hands-on Labs

## Lab 1 — Create a GKE Autopilot Cluster

### Objective

Create a Kubernetes cluster, authenticate, and inspect cluster resources.

**Cost warning:** GKE clusters, running workloads, persistent disks and load balancers can incur charges. Complete the cleanup section after practice.

### Method 1 — Google Cloud Console

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Select your project with billing enabled.
3. Navigate to **APIs & Services → Library**.
4. Search for Kubernetes Engine API.
5. Click **Enable**.
6. Navigate to **Kubernetes Engine → Clusters**.
7. Click **Create**.
8. Select **Autopilot**.

Configure the following values.

| Configuration | Value |
|---|---|
| Cluster name | ace-autopilot |
| Region | asia-south1 |
| Network | default, if available |
| Release channel | Regular |
| Remaining settings | Defaults |

9. Click **Create**.
10. Wait for the cluster to become ready.
11. Open the cluster and click **Connect**.
12. Select **Run in Cloud Shell** where available.

### Method 2 — CLI

Open Google Cloud Shell.

```bash
export PROJECT_ID="$(gcloud config get-value project)"
export REGION="asia-south1"
export CLUSTER="ace-autopilot"

echo "$PROJECT_ID"
```

Ensure the displayed project is the intended lab project.

```bash
gcloud services enable \
  container.googleapis.com \
  compute.googleapis.com \
  artifactregistry.googleapis.com
```

Create the cluster.

```bash
gcloud container clusters create-auto "$CLUSTER" \
  --region="$REGION" \
  --project="$PROJECT_ID"
```

Get cluster credentials.

```bash
gcloud container clusters get-credentials "$CLUSTER" \
  --region="$REGION" \
  --project="$PROJECT_ID"
```

Verify the cluster.

```bash
gcloud container clusters list
```

```bash
kubectl cluster-info
```

```bash
kubectl get nodes
```

```bash
kubectl get namespaces
```

Autopilot may have little or no application node capacity before workloads are deployed. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/deploy-app-cluster?utm_source=chatgpt.com)

---

## Lab 2 — Deploy a Containerized Application

### Architecture

```mermaid
flowchart TD
    A[Browser] --> B[Google Cloud Load Balancer]
    B --> C[Kubernetes Service]
    C --> D[Hello Pod 1]
    C --> E[Hello Pod 2]
    C --> F[Hello Pod 3]
```

### Method 1 — GUI

1. Navigate to **Kubernetes Engine → Workloads**.
2. Click **Deploy**.
3. Select an existing container image.
4. Enter the following image.

```text
us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0
```

5. Continue to the deployment configuration.

| Configuration | Value |
|---|---|
| Deployment name | hello-app |
| Cluster | ace-autopilot |
| Namespace | default |
| Replicas | 3 |
| Container port | 8080 |

6. Click **Deploy**.
7. Wait until the application Pods are running.
8. Open the deployment to inspect its Pods, events and logs.

### Method 2 — CLI

Create the deployment YAML directly in Cloud Shell.

```bash
cat > hello-app.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hello-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: hello-app

  template:
    metadata:
      labels:
        app: hello-app

    spec:
      containers:
        - name: hello-app
          image: us-docker.pkg.dev/google-samples/containers/gke/hello-app:1.0

          ports:
            - containerPort: 8080

          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"

          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
EOF
```

Deploy the application.

```bash
kubectl apply -f hello-app.yaml
```

Wait for deployment completion.

```bash
kubectl rollout status deployment/hello-app \
  --timeout=15m
```

Verify resources.

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
kubectl get nodes
```

### Expected output

```text
NAME        READY   UP-TO-DATE   AVAILABLE
hello-app   3/3     3            3
```

---

## Lab 3 — Expose the Application

### Method 1 — GUI

1. Navigate to **Kubernetes Engine → Workloads**.
2. Select `hello-app`.
3. Click **Actions → Expose**.
4. Configure the following values.

| Property | Value |
|---|---|
| Service name | hello-service |
| Service type | LoadBalancer |
| Port | 80 |
| Target port | 8080 |
| Protocol | TCP |

5. Click **Expose**.
6. Wait for the external IP address.
7. Access the external IP through a browser. [docs.cloud.google.com](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/exposing-apps?utm_source=chatgpt.com)

### Method 2 — CLI

```bash
kubectl expose deployment hello-app \
  --name=hello-service \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080
```

Monitor Service creation.

```bash
kubectl get service hello-service --watch
```

Press `Ctrl+C` after the external IP appears.

```bash
export EXTERNAL_IP=$(kubectl get service hello-service \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
```

```bash
echo "$EXTERNAL_IP"
```

Test the application.

```bash
curl "http://${EXTERNAL_IP}"
```

### Expected output

```text
Hello, world!
Version: 1.0.0
Hostname: hello-app-xxxxxxxxxx-xxxxx
```

This lab intentionally exposes a public demonstration application. Use private connectivity or appropriate authentication for sensitive workloads.

---

## Lab 4 — Test Kubernetes Self-Healing

View running Pods.

```bash
kubectl get pods -l app=hello-app
```

Store one Pod name.

```bash
POD_NAME=$(kubectl get pods \
  -l app=hello-app \
  -o jsonpath='{.items[0].metadata.name}')
```

Delete the Pod.

```bash
kubectl delete pod "$POD_NAME"
```

Monitor Pods.

```bash
kubectl get pods -l app=hello-app --watch
```

### Expected result

- One Pod is deleted.
- ReplicaSet detects the missing replica.
- A replacement Pod is created.
- The deployment returns to three available replicas.

Press `Ctrl+C` to exit monitoring.

---

## Lab 5 — Configure Horizontal Pod Autoscaling

### GUI

1. Navigate to **Kubernetes Engine → Workloads**.
2. Open `hello-app`.
3. Select the autoscaling action from the deployment controls.
4. Configure minimum replicas as `2`.
5. Configure maximum replicas as `10`.
6. Configure CPU utilization as `50%`.
7. Save the configuration.

### CLI

```bash
kubectl autoscale deployment hello-app \
  --cpu-percent=50 \
  --min=2 \
  --max=10
```

Verify the HPA.

```bash
kubectl get hpa
```

```bash
kubectl describe hpa hello-app
```

Check resource utilization once metrics become available.

```bash
kubectl top pods
```

```bash
kubectl top nodes
```

### Generate test traffic

Run a temporary load generator against the internal lab Service.

```bash
kubectl run load-generator \
  --image=busybox:1.36 \
  --restart=Never \
  -- /bin/sh -c \
  'for i in 1 2 3 4 5 6 7 8; do
     while true; do
       wget -q -O- http://hello-service >/dev/null
     done &
   done
   wait'
```

Monitor autoscaling.

```bash
kubectl get hpa --watch
```

In another Cloud Shell terminal, inspect the Pods.

```bash
kubectl get pods --watch
```

Actual scaling depends on the observed CPU load. The lightweight sample application may require additional traffic to exceed the target.

### Stop the load generator

```bash
kubectl delete pod load-generator
```

Observe the replica count over the next several minutes.

```bash
kubectl get hpa
```

HPA uses stabilization behavior to avoid rapid scaling changes.

---

## Lab 6 — Rolling Update and Rollback

### Step 1 — Check current image

```bash
kubectl get deployment hello-app \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

### Step 2 — Update application version

```bash
kubectl set image deployment/hello-app \
  hello-app=us-docker.pkg.dev/google-samples/containers/gke/hello-app:2.0
```

### Step 3 — Monitor deployment

```bash
kubectl rollout status deployment/hello-app \
  --timeout=15m
```

```bash
kubectl get replicasets
```

### Step 4 — Test the application

```bash
curl "http://${EXTERNAL_IP}"
```

Expected version:

```text
Version: 2.0.0
```

### Step 5 — View revision history

```bash
kubectl rollout history deployment/hello-app
```

### Step 6 — Rollback

```bash
kubectl rollout undo deployment/hello-app
```

```bash
kubectl rollout status deployment/hello-app \
  --timeout=15m
```

```bash
curl "http://${EXTERNAL_IP}"
```

The previous application version should become available again.

---

## Lab 7 — Create Standard Cluster and Manage Node Pools

This is a separate lab because Autopilot automatically manages node infrastructure.

### GUI

1. Navigate to **Kubernetes Engine → Clusters**.
2. Click **Create**.
3. Select **Standard**.
4. Configure the cluster.

| Configuration | Value |
|---|---|
| Cluster name | ace-standard |
| Location type | Zonal |
| Zone | asia-south1-a |
| Machine type | e2-standard-2 |
| Number of nodes | 1 |
| Boot disk | 30 GB |
| Release channel | Regular |

5. Click **Create**.

### CLI

```bash
export STANDARD_CLUSTER="ace-standard"
export ZONE="asia-south1-a"
```

```bash
gcloud container clusters create "$STANDARD_CLUSTER" \
  --zone="$ZONE" \
  --machine-type=e2-standard-2 \
  --num-nodes=1 \
  --disk-size=30 \
  --release-channel=regular \
  --enable-ip-alias \
  --workload-pool="${PROJECT_ID}.svc.id.goog"
```

Authenticate.

```bash
gcloud container clusters get-credentials \
  "$STANDARD_CLUSTER" \
  --zone="$ZONE"
```

### Add a node pool

```bash
gcloud container node-pools create backend-pool \
  --cluster="$STANDARD_CLUSTER" \
  --zone="$ZONE" \
  --machine-type=e2-standard-2 \
  --num-nodes=1 \
  --disk-size=30
```

### List node pools

```bash
gcloud container node-pools list \
  --cluster="$STANDARD_CLUSTER" \
  --zone="$ZONE"
```

### View node pool membership

```bash
kubectl get nodes \
  -L cloud.google.com/gke-nodepool
```

### Enable node pool autoscaling

```bash
gcloud container clusters update "$STANDARD_CLUSTER" \
  --zone="$ZONE" \
  --node-pool=backend-pool \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=3
```

### Modify autoscaling limits

```bash
gcloud container clusters update "$STANDARD_CLUSTER" \
  --zone="$ZONE" \
  --node-pool=backend-pool \
  --enable-autoscaling \
  --min-nodes=1 \
  --max-nodes=5
```

### Remove the additional node pool

```bash
gcloud container node-pools delete backend-pool \
  --cluster="$STANDARD_CLUSTER" \
  --zone="$ZONE"
```

For production environments, verify workload placement and remaining capacity before deleting a node pool.

---

# 17. GKE Monitoring and Troubleshooting

## Monitoring through GUI

Navigate to the following Google Cloud Console sections.

| Console section | Information |
|---|---|
| Kubernetes Engine → Clusters | Cluster health and configuration |
| Kubernetes Engine → Workloads | Deployment and Pod status |
| Kubernetes Engine → Services & Ingress | Network endpoints |
| Kubernetes Engine → Storage | Persistent storage |
| Logging → Logs Explorer | Application and system logs |
| Monitoring → Metrics Explorer | CPU, memory and infrastructure metrics |

### Logs Explorer query

```text
resource.type="k8s_container"
resource.labels.cluster_name="ace-autopilot"
resource.labels.namespace_name="default"
```

Only error logs:

```text
resource.type="k8s_container"
resource.labels.cluster_name="ace-autopilot"
severity>=ERROR
```

## Common Kubernetes errors

| Error | Possible reason | Troubleshooting |
|---|---|---|
| CrashLoopBackOff | Application repeatedly crashes | Check current and previous logs |
| ImagePullBackOff | Invalid image or missing permissions | Verify image and registry access |
| ErrImagePull | Image download failed | Inspect Pod events |
| Pending | Insufficient resources or scheduling constraints | Check requests, nodes and events |
| OOMKilled | Memory exhaustion | Inspect memory usage and limits |
| ContainerCreating | Image, networking or storage setup | Inspect Pod events |
| Forbidden | Missing IAM or RBAC permissions | Verify identity and permissions |
| External IP pending | Load balancer provisioning or quota issue | Describe Service |

### Important troubleshooting commands

```bash
kubectl get pods -A
```

```bash
kubectl describe pod POD_NAME
```

```bash
kubectl logs POD_NAME
```

```bash
kubectl logs POD_NAME --previous
```

```bash
kubectl logs -f POD_NAME
```

```bash
kubectl get events \
  --sort-by='.metadata.creationTimestamp'
```

```bash
kubectl top pods
```

```bash
kubectl top nodes
```

```bash
kubectl exec -it POD_NAME -- /bin/sh
```

The last command requires a container image containing a shell.

---

# 18. Lab Cleanup

Switch back to the Autopilot cluster.

```bash
gcloud container clusters get-credentials ace-autopilot \
  --region=asia-south1
```

Delete the load balancer Service first.

```bash
kubectl delete service hello-service \
  --ignore-not-found
```

Delete the remaining lab workloads.

```bash
kubectl delete pod load-generator \
  --ignore-not-found

kubectl delete hpa hello-app \
  --ignore-not-found

kubectl delete deployment hello-app \
  --ignore-not-found
```

Delete the Autopilot cluster.

```bash
gcloud container clusters delete ace-autopilot \
  --region=asia-south1
```

Delete the Standard cluster if created.

```bash
gcloud container clusters delete ace-standard \
  --zone=asia-south1-a
```

Verify remaining infrastructure.

```bash
gcloud container clusters list

gcloud compute forwarding-rules list

gcloud compute disks list

gcloud compute addresses list
```

Inspect any remaining lab resources before deleting them.

---

# 19. GKE vs Compute Engine vs Cloud Run

| Feature | Compute Engine | GKE | Cloud Run |
|---|---|---|---|
| Service model | Virtual machines | Managed Kubernetes | Serverless containers |
| OS control | Full | Depends on mode | No host management |
| Kubernetes | Optional, self-managed | Native | No user-managed cluster |
| Autoscaling | MIG | HPA, VPA, node scaling | Built-in |
| Operational complexity | Higher | Medium to high | Low |
| Scale to zero | Configurable in some setups | Requires suitable configuration | Supported |
| Best use case | VM-based applications | Complex container platforms | Stateless APIs and event-driven services |

### ACE decision-making

| Scenario | Recommended service |
|---|---|
| Application requires operating system control | Compute Engine |
| Deploy stateless HTTP API with minimum management | Cloud Run |
| Existing Kubernetes application | GKE |
| Kubernetes with minimum infrastructure management | GKE Autopilot |
| Kubernetes with custom node pools | GKE Standard |
| VM fleet requiring autoscaling | Managed Instance Group |
| Event-driven function | Cloud Run functions |

---

# 20. ACE Exam Practice Questions

### Q1. An organization wants to deploy Kubernetes applications with minimum infrastructure management. Which service should it select?

A. Compute Engine  
B. GKE Standard  
C. GKE Autopilot  
D. Managed Instance Group  

**Answer — C. GKE Autopilot**

Google manages worker node provisioning and infrastructure scaling.

### Q2. An application needs to increase its number of Pods when CPU utilization exceeds 70%. What should you configure?

**Answer — Horizontal Pod Autoscaler.**

### Q3. Pods remain pending because worker nodes have insufficient CPU and memory. What should you configure?

**Answer — Cluster Autoscaler**, assuming suitable node configurations and sufficient quota are available.

### Q4. An application requires a stable internal endpoint for communication between microservices.

**Answer — ClusterIP Service.**

### Q5. A GKE application needs to securely access Cloud Storage without downloading credentials.

**Answer — Workload Identity Federation for GKE.**

### Q6. A company wants to run a logging agent on every eligible worker node.

**Answer — DaemonSet.**

### Q7. Which Kubernetes object should be used for a database requiring stable Pod identities?

**Answer — StatefulSet.**

### Q8. A production environment requires control plane availability during a single-zone outage.

**Answer — Regional GKE cluster.**

### Q9. An application needs to automatically adjust CPU and memory requests based on historical utilization.

**Answer — Vertical Pod Autoscaler.**

### Q10. A private GKE node needs outbound connectivity to an external internet repository without receiving an external IP address.

**Answer — Cloud NAT**, with appropriate routing and firewall configuration.

### Q11. A new deployment version is causing application failures. How can you restore the previous version?

```bash
kubectl rollout undo deployment/APP_NAME
```

### Q12. Multiple HTTP applications need to share a load balancer with path-based routing.

**Answer — GKE Ingress or an appropriately configured Gateway.**

---

# 21. Last-Minute Revision Cheat Sheet

| Keyword | Remember |
|---|---|
| Pod | Smallest deployable unit |
| Node | Worker VM |
| Cluster | Control plane and worker infrastructure |
| Node Pool | Group of similarly configured nodes |
| Deployment | Stateless application management |
| StatefulSet | Stable workload identities |
| DaemonSet | Pod on every eligible node |
| ReplicaSet | Maintains replica count |
| ClusterIP | Internal Service |
| NodePort | Port exposed on nodes |
| LoadBalancer | Cloud load balancer |
| Ingress | HTTP/HTTPS routing |
| Gateway API | Advanced traffic routing |
| HPA | Change Pod count |
| VPA | Change resource requests |
| Cluster Autoscaler | Change node count |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration |
| PVC | Storage request |
| Workload Identity | Workload access to Google APIs |
| Autopilot | Minimum node administration |
| Standard | Infrastructure control |
| Regional cluster | Highly available control plane |
| Private nodes | No external node IPs |
| Cloud NAT | Outbound internet access |

---

# 22. Official Google Cloud References

- [GKE Overview](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)
- [GKE Architecture](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-architecture)
- [Autopilot vs Standard](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/choose-cluster-mode)
- [Cluster Configuration](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/configuration-overview)
- [Node Pools](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/node-pools)
- [Deploy an Application](https://docs.cloud.google.com/kubernetes-engine/docs/deploy-app-cluster)
- [Expose Applications Using Services](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/exposing-apps)
- [Horizontal Pod Autoscaling](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/horizontalpodautoscaler)
- [Vertical Pod Autoscaling](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/verticalpodautoscaler)
- [Cluster Autoscaler](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)
- [Workload Identity Federation](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)
- [GKE Pricing](https://cloud.google.com/kubernetes-engine/pricing)

**Training note:** The lab commands are designed for Google Cloud Shell with billing, permissions, quota and suitable networking available. I checked the core workflows against Google's documentation but have not executed them against a live GCP project.
