# Kubernetes Controller Manager

## What is Controller Manager?

The **Kubernetes Controller Manager (`kube-controller-manager`)** is a control plane component that runs controllers to ensure the actual state of the Kubernetes cluster matches the desired state.

In simple terms, **it continuously checks the cluster and takes action when something doesn't match the desired configuration.**

## Simple Example

Suppose you create a Deployment with 3 replicas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3  # Kubernetes should maintain 3 replicas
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
          image: nginx
```

### What happens?

1. You create a Deployment requesting 3 replicas.
2. The API Server stores the desired state.
3. The Deployment controller notices the requested replica count.
4. It creates a ReplicaSet, which works to maintain 3 Pods.
5. If a Pod disappears, the controllers detect the mismatch and initiate the actions needed to restore the desired state.

**Important:** The controller manager coordinates multiple controllers. The Deployment controller manages Deployments and ReplicaSets, while the ReplicaSet controller ensures the required number of Pods exists.

## How It Works

```text
User creates Deployment (3 replicas)
              |
              v
         API Server
              |
              v
      Controller Manager
              |
              v
       Deployment Controller
              |
              v
         ReplicaSet
              |
              v
        3 Pods maintained
              |
              v
   Pod deleted unexpectedly?
              |
              v
Controller detects the mismatch
              |
              v
Replacement Pod is created
```

## Important Controllers

| Controller | Responsibility |
|---|---|
| Node Controller | Detects node failures and monitors node status |
| Deployment Controller | Manages Deployment state and ReplicaSets |
| ReplicaSet Controller | Maintains the desired number of Pods |
| Job Controller | Tracks Jobs and their completion |
| Namespace Controller | Handles namespace lifecycle and deletion |
| EndpointSlice Controller | Maintains EndpointSlices for Services |

## How to Check Controller Manager

On a self-managed Kubernetes cluster, run:

```bash
# Check whether kube-controller-manager is running as a Pod
kubectl get pods -n kube-system | grep kube-controller-manager
```

On a kubeadm-based control-plane node, you can also check its static Pod manifest:

```bash
# View the controller manager configuration and startup arguments
sudo cat /etc/kubernetes/manifests/kube-controller-manager.yaml
```

**Note:** On managed Kubernetes services such as EKS, the cloud provider manages the control plane, so you generally won't have direct access to the controller manager Pod.

## Controller Manager vs Scheduler

| Component | Responsibility |
|---|---|
| Controller Manager | Ensures the cluster moves toward the desired state |
| Scheduler | Selects a suitable node for a newly created, unscheduled Pod |
| API Server | Exposes the Kubernetes API and handles requests |
| etcd | Stores Kubernetes cluster state |

## DevOps Interview Answer

> The Kubernetes Controller Manager is a control plane component that runs multiple controllers. These controllers continuously compare the desired state with the actual cluster state and take corrective actions when necessary. For example, if a Deployment requires three replicas and a Pod disappears, the controllers work together to restore the required replica count.

## Key Point to Remember

**Controller Manager = Maintains the desired state of the cluster through controllers.**