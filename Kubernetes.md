## 1. Basic Concepts

| Concept | Description |
|---|---|
| **Kubernetes (K8s)** | A system for managing and scaling containerized applications. |
| **Cluster** | A group of machines managed by Kubernetes. |
| **Node** | A physical or virtual machine inside a cluster. |
| **Container** | A package that runs an application and its dependencies. |
| **Pod** | The smallest deployable unit in Kubernetes. It contains one or more containers. |
| **Namespace** | A logical way to separate resources inside a cluster. |
| **kubectl** | The command-line tool used to manage Kubernetes. |

## 2. Application Management

| Concept | Description |
|---|---|
| **pod.yaml** | An example YAML manifest that defines a Pod. |
| **Deployment** | Manages Pods, replicas, updates, and recovery. |
| **ReplicaSet** | Ensures that a specified number of Pods are running. |
| **StatefulSet** | Manages applications that need stable identities and storage, such as databases. |
| **DaemonSet** | Runs a Pod on every selected Node. |

## 3. Networking

| Concept | Description |
|---|---|
| **Service** | Provides a stable network address for accessing Pods. |
| **ClusterIP** | Makes a Service accessible only inside the cluster. |
| **NodePort** | Exposes a Service through a port on each Node. |
| **LoadBalancer** | Exposes a Service using an external load balancer. |
| **Ingress** | Manages external HTTP and HTTPS traffic to Services. |
| **Ingress Controller** | Implements Ingress rules, for example, NGINX Ingress Controller. |

## 4. Configuration and Storage
| Concept | Description |
|---|---|
| **ConfigMap** | Stores application configuration, such as environment variables. |
| **Secret** | Stores sensitive data, such as passwords and tokens. |
| **Volume** | Provides storage that can be mounted inside a Pod. |
| **PersistentVolume (PV)** | Represents persistent storage in the cluster. |
| **PersistentVolumeClaim (PVC)** | Requests storage for an application. |
| **StorageClass** | Defines how storage volumes are provisioned. |

## 5. Resources and Health Checks

| Concept | Description |
|---|---|
| **Requests** | The minimum CPU and memory resources required by a container. |
| **Limits** | The maximum CPU and memory resources a container can use. |
| **Liveness Probe** | Checks whether an application is running. |
| **Readiness Probe** | Checks whether an application is ready to receive traffic. |
| **Startup Probe** | Checks whether an application has finished starting. |
| **HPA (Horizontal Pod Autoscaler)** | Automatically increases or decreases the number of Pods. |
| **Taints and Tolerations** | Control which Pods can run on specific Nodes. |
| **Labels** | Key-value tags used to identify Kubernetes resources. |
| **Selectors** | Find resources using their labels. |

## 6. Common kubectl(کیوکاتل) Commands
| Command | Description |
|---|---|
| `kubectl get nodes` | List all Nodes. |
| `kubectl get pods` | List Pods. |
| `kubectl get deployments` | List Deployments. |
| `kubectl get services` | List Services. |
| `kubectl get all` | List common Kubernetes resources. |
| `kubectl describe pod NAME` | Show detailed Pod information. |
| `kubectl logs POD_NAME` | View Pod logs. |
| `kubectl exec -it POD_NAME -- sh` | Open a shell inside a Pod. |
| `kubectl apply -f pod.yaml` | Create or update resources from a YAML file. |
| `kubectl delete -f pod.yaml` | Delete resources defined in a YAML file. |
| `kubectl get pods -A` | List Pods in all Namespaces. |
| `kubectl scale deployment NAME --replicas=3` | Set a Deployment to 3 replicas. |
