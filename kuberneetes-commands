# **Kubernetes Fundamentals & Troubleshooting Commands**

A GitHub-ready Kubernetes command reference guide for beginners, DevOps engineers, and interview preparation.

Since you are practising Kubernetes using **KIND (Kubernetes in Docker)**, you can execute most of these commands directly on your existing local cluster.&#x20;

## **1. GitHub repository structure**

Create a repository named `kubernetes-fundamentals-and-troubleshooting`.

```
kubernetes-fundamentals-and-troubleshooting/
├── README.md
├── fundamentals/
│   ├── 01-cluster.md
│   ├── 02-nodes.md
│   ├── 03-pods.md
│   ├── 04-deployments.md
│   ├── 05-services.md
│   ├── 06-namespaces.md
│   ├── 07-configmaps.md
│   ├── 08-secrets.md
│   └── 09-storage.md
├── manifests/
│   ├── pod.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── troubleshooting/
    ├── pod-troubleshooting.md
    ├── node-troubleshooting.md
    ├── network-troubleshooting.md
    └── real-time-scenarios.md
```

## **2. Kubernetes architecture**

Basic Kubernetes cluster architecture

| Component          | Responsibility                                   |
| ------------------ | ------------------------------------------------ |
| Cluster            | Group of nodes managed by Kubernetes             |
| Control Plane      | Manages the cluster                              |
| API Server         | Handles Kubernetes API requests                  |
| etcd               | Stores cluster state                             |
| Scheduler          | Selects suitable nodes for Pods                  |
| Controller Manager | Reconciles desired and actual state              |
| Worker Node        | Runs application workloads                       |
| Kubelet            | Ensures assigned Pods and containers are running |
| Pod                | Smallest deployable Kubernetes unit              |
| Service            | Provides stable network access to Pods           |
| kubectl            | CLI used to interact with Kubernetes             |

# **Part 1: Fundamental commands**

## **3. Cluster commands**

| Command                                    | Explanation                          |
| ------------------------------------------ | ------------------------------------ |
| `kubectl version`                          | Check client and server versions     |
| `kubectl cluster-info`                     | Display cluster information          |
| `kubectl cluster-info dump`                | Display detailed cluster diagnostics |
| `kubectl get nodes`                        | List cluster nodes                   |
| `kubectl api-resources`                    | List supported Kubernetes resources  |
| `kubectl api-versions`                     | List supported API versions          |
| `kubectl config view`                      | Display kubeconfig configuration     |
| `kubectl config get-contexts`              | List available contexts              |
| `kubectl config current-context`           | Check currently selected context     |
| `kubectl config use-context kind-learning` | Switch to the KIND learning cluster  |

### **KIND commands**

```
kind get clusters

kind create cluster --name learning

kind get nodes --name learning

kind delete cluster --name learning
```

**Note:** Deleting a KIND cluster removes its Kubernetes workloads and cluster data.

## **4. Node commands**

```
kubectl get nodes
```

Displays all nodes and their current status.

```
kubectl get nodes -o wide
```

Displays additional information such as internal IP address, OS and container runtime.

```
kubectl describe node learning-worker
```

Displays detailed node information, allocated resources, conditions and events.

```
kubectl top nodes
```

Displays CPU and memory usage. Requires Metrics Server.

```
kubectl cordon learning-worker
```

Prevents new Pods from being scheduled on the node.

```
kubectl drain learning-worker --ignore-daemonsets
```

Evicts eligible Pods from the node for maintenance. This can disrupt applications and may be blocked by workload safety constraints.

```
kubectl uncordon learning-worker
```

Allows new Pods to be scheduled again.

## **5. Pod commands**

| Command                         | Explanation                      |
| ------------------------------- | -------------------------------- |
| `kubectl get pods`              | List Pods in current namespace   |
| `kubectl get pods -A`           | List Pods across all namespaces  |
| `kubectl get pods -o wide`      | Display Pod IP and assigned node |
| `kubectl get pods -w`           | Watch Pod status changes         |
| `kubectl describe pod nginx`    | Display detailed Pod information |
| `kubectl get pod nginx -o yaml` | Display Pod configuration        |
| `kubectl delete pod nginx`      | Delete a Pod                     |
| `kubectl edit pod nginx`        | Edit supported Pod properties    |

### **Create a Pod**

```
kubectl run nginx --image=nginx:alpine
```

### **Enter a running container**

```
kubectl exec -it nginx -- /bin/sh
```

### **Check container logs**

```
kubectl logs nginx
```

### **Watch live logs**

```
kubectl logs -f nginx
```

### **Check previous container logs**

```
kubectl logs nginx --previous
```

Useful when a container has crashed and restarted.

### **Copy files**

```
kubectl cp nginx:/etc/nginx/nginx.conf ./nginx.conf
```

Copies a file from the container to your local machine. Requires `tar` inside the container.

## **6. Deployment commands**

A Deployment manages application replicas, rolling updates and Pod replacement.

```
kubectl create deployment nginx-deployment \
  --image=nginx:alpine \
  --replicas=3
```

Deployment manages ReplicaSets, which maintain the required number of Pods.

| Command                                                  | Explanation                    |
| -------------------------------------------------------- | ------------------------------ |
| `kubectl get deployments`                                | List Deployments               |
| `kubectl get rs`                                         | List ReplicaSets               |
| `kubectl describe deployment nginx-deployment`           | Check Deployment details       |
| `kubectl scale deployment nginx-deployment --replicas=5` | Scale to five replicas         |
| `kubectl rollout status deployment/nginx-deployment`     | Check rollout progress         |
| `kubectl rollout history deployment/nginx-deployment`    | Check revision history         |
| `kubectl rollout undo deployment/nginx-deployment`       | Roll back to previous revision |
| `kubectl rollout restart deployment/nginx-deployment`    | Restart Pods through a rollout |
| `kubectl rollout pause deployment/nginx-deployment`      | Pause Deployment rollout       |
| `kubectl rollout resume deployment/nginx-deployment`     | Resume rollout                 |

### **Update container image**

```
kubectl set image deployment/nginx-deployment \
  nginx=nginx:stable-alpine
```

This triggers a rolling update.

## **7. Service commands**

A Service provides a stable endpoint for accessing application Pods.

**ClusterIP**

Access from inside the cluster

**NodePort**

Access through a node IP and port

**LoadBalancer**

Access through an external load balancer

### **Create ClusterIP Service**

```
kubectl expose deployment nginx-deployment \
  --name=nginx-service \
  --type=ClusterIP \
  --port=80 \
  --target-port=80
```

### **Create NodePort Service**

```
kubectl expose deployment nginx-deployment \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

### **Create LoadBalancer Service**

```
kubectl expose deployment nginx-deployment \
  --name=nginx-lb \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80
```

LoadBalancer requires a supported load balancer implementation.

### **Service management commands**

| Command                              | Explanation                          |
| ------------------------------------ | ------------------------------------ |
| `kubectl get svc`                    | List Services                        |
| `kubectl get svc -o wide`            | Display additional Service details   |
| `kubectl describe svc nginx-service` | Check ports, selectors and endpoints |
| `kubectl get endpointslices`         | Check Service backend endpoints      |
| `kubectl edit svc nginx-service`     | Modify Service configuration         |
| `kubectl delete svc nginx-service`   | Delete Service                       |

### **Access application from localhost**

```
kubectl port-forward svc/nginx-service 8080:80
```

Open:

[http://localhost:8080](http://localhost:8080?utm_source=chatgpt.com)

This is particularly useful for KIND on macOS, where Docker node IP addresses are generally not directly accessible from the host.

## **8. Namespace commands**

Namespaces logically separate Kubernetes resources.

```
kubectl get namespaces
```

```
kubectl create namespace dev
kubectl create namespace test
kubectl create namespace prod
```

Create a Pod inside a specific namespace:

```
kubectl run nginx --image=nginx:alpine -n dev
```

| Command                                                    | Explanation                        |
| ---------------------------------------------------------- | ---------------------------------- |
| `kubectl get pods -n dev`                                  | List Pods in dev namespace         |
| `kubectl get all -n dev`                                   | List common resources in dev       |
| `kubectl get pods -A`                                      | List Pods across all namespaces    |
| `kubectl config set-context --current --namespace=dev`     | Set default namespace to dev       |
| `kubectl config set-context --current --namespace=default` | Switch back to default namespace   |
| `kubectl delete namespace dev`                             | Delete namespace and its resources |

## **9. ConfigMap commands**

ConfigMaps store non-sensitive application configuration.

```
kubectl create configmap app-config \
  --from-literal=APP_ENV=development \
  --from-literal=PORT=3000
```

```
kubectl get configmaps

kubectl describe configmap app-config

kubectl get configmap app-config -o yaml

kubectl edit configmap app-config

kubectl delete configmap app-config
```

Example use cases: application ports, environment names, feature flags and configuration files.

## **10. Secret commands**

Secrets store sensitive information such as database credentials and API keys.

```
kubectl create secret generic app-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=example-password
```

```
kubectl get secrets

kubectl describe secret app-secret

kubectl delete secret app-secret
```

**Important:** Kubernetes Secrets use Base64 encoding, which is not encryption. Never upload actual credentials or Secret values to GitHub.

## **11. Storage commands**

| Command                           | Explanation                 |
| --------------------------------- | --------------------------- |
| `kubectl get pv`                  | List PersistentVolumes      |
| `kubectl get pvc`                 | List PersistentVolumeClaims |
| `kubectl get storageclass`        | List StorageClasses         |
| `kubectl describe pv <pv-name>`   | Check volume details        |
| `kubectl describe pvc <pvc-name>` | Troubleshoot storage claims |

## **12. YAML management commands**

| Command                                             | Explanation                        |
| --------------------------------------------------- | ---------------------------------- |
| `kubectl apply -f deployment.yaml`                  | Create or update resources         |
| `kubectl create -f deployment.yaml`                 | Create resources                   |
| `kubectl delete -f deployment.yaml`                 | Delete resources defined in file   |
| `kubectl apply -f manifests/`                       | Apply manifests in directory       |
| `kubectl diff -f deployment.yaml`                   | Preview configuration differences  |
| `kubectl explain deployment`                        | Display resource documentation     |
| `kubectl explain pod.spec.containers`               | Explain specific YAML fields       |
| `kubectl apply -f deployment.yaml --dry-run=client` | Preview without creating resources |
| `kubectl apply -f deployment.yaml --dry-run=server` | Validate against API server        |

# **Part 2: Kubernetes troubleshooting**

## **13. Essential troubleshooting commands**

These are the most important commands for a DevOps engineer working in a production Kubernetes environment.

| Command                                                       | Purpose                            |
| ------------------------------------------------------------- | ---------------------------------- |
| `kubectl get pods -A`                                         | Identify unhealthy Pods            |
| `kubectl get nodes`                                           | Check node availability            |
| `kubectl describe pod <pod-name>`                             | Identify Pod failure reasons       |
| `kubectl logs <pod-name>`                                     | Check application errors           |
| `kubectl logs <pod-name> --previous`                          | Check crashed container logs       |
| `kubectl get events -A --sort-by=.metadata.creationTimestamp` | Check recent cluster events        |
| `kubectl top pods -A`                                         | Check Pod resource usage           |
| `kubectl top nodes`                                           | Check node resource usage          |
| `kubectl get svc -A`                                          | Check network Services             |
| `kubectl get endpointslices -A`                               | Check Service backend availability |
| `kubectl get pvc -A`                                          | Check storage issues               |
| `kubectl get pods -n kube-system`                             | Check system components            |

## **14. Kubernetes troubleshooting workflow**

## **15. Common Pod errors**

| Pod status                   | Possible reason                                      |
| ---------------------------- | ---------------------------------------------------- |
| `Pending`                    | Insufficient resources, scheduling or storage issues |
| `CrashLoopBackOff`           | Application repeatedly crashes                       |
| `ImagePullBackOff`           | Unable to download container image                   |
| `ErrImagePull`               | Container image pull failed                          |
| `OOMKilled`                  | Container exceeded available memory                  |
| `ContainerCreating`          | Container, network or volume setup in progress       |
| `CreateContainerConfigError` | Missing ConfigMap, Secret or invalid configuration   |
| `Evicted`                    | Node resource pressure or eviction                   |
| `Terminating`                | Pod deletion in progress                             |
| `Running 0/1`                | Container is not ready                               |

## **Scenario 1: Pod keeps restarting — CrashLoopBackOff**

**Possible causes:** application errors, incorrect environment variables, database connection failure, failing liveness probe or insufficient memory.

### **Troubleshooting commands**

```
kubectl get pods

kubectl describe pod <pod-name>

kubectl logs <pod-name>

kubectl logs <pod-name> --previous

kubectl get pod <pod-name> -o yaml
```

### **Practical exercise**

Create a container that intentionally fails:

```
kubectl run crash-demo \
  --image=busybox:1.36 \
  --restart=Always \
  -- /bin/sh -c 'echo Application failed; exit 1'
```

```
kubectl get pods -w

kubectl logs crash-demo --previous

kubectl describe pod crash-demo
```

Cleanup:

```
kubectl delete pod crash-demo
```

**Interview answer:** I first check the Pod status, inspect events using `kubectl describe`, and analyse current and previous container logs. Based on the root cause, I fix the application configuration, resource limits or health probes and verify the application.

## **Scenario 2: Pod is stuck in Pending state**

**Possible causes:** insufficient CPU or memory, node taints, node affinity rules, unavailable PersistentVolumes or unschedulable nodes.

```
kubectl describe pod <pod-name>

kubectl get nodes

kubectl describe nodes

kubectl top nodes

kubectl get pvc

kubectl get events --sort-by=.metadata.creationTimestamp
```

Look for events such as:

```
FailedScheduling
Insufficient cpu
Insufficient memory
```

**Solution:** Adjust resource requests, add cluster capacity, resolve scheduling restrictions or fix storage configuration based on the actual error.

## **Scenario 3: ImagePullBackOff**

**Possible causes:** incorrect image name, invalid tag, private registry authentication failure or registry connectivity issues.

### **Reproduce the issue**

```
kubectl create deployment image-demo \
  --image=nginx:invalid-tag
```

### **Investigate**

```
kubectl get pods

kubectl describe pod <pod-name>

kubectl get events
```

### **Fix**

```
kubectl set image deployment/image-demo \
  nginx=nginx:alpine
```

### **Verify**

```
kubectl rollout status deployment/image-demo

kubectl get pods
```

Cleanup:

```
kubectl delete deployment image-demo
```

For private registries such as Amazon ECR, also check registry authentication and image pull permissions.

## **Scenario 4: Pod is OOMKilled**

OOM means Out of Memory.

```
kubectl describe pod <pod-name>

kubectl top pod <pod-name>

kubectl get pod <pod-name> -o yaml

kubectl logs <pod-name> --previous
```

Check for:

```
Last State: Terminated
Reason: OOMKilled
Exit Code: 137
```

Example resource configuration:

```
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

**Solution:** Investigate memory leaks, measure actual application usage and adjust memory requests and limits appropriately.

Exit code 137 alone does not prove an out-of-memory failure; check the termination reason.

## **Scenario 5: Application is running but not accessible**

### **Step 1: Check Pods**

```
kubectl get pods -o wide
```

### **Step 2: Check Service**

```
kubectl get svc

kubectl describe svc nginx-service
```

### **Step 3: Check labels and endpoints**

```
kubectl get pods --show-labels

kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

The Service selector must match the Pod labels.

### **Step 4: Test internal connectivity**

```
kubectl run network-debug \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it -- sh
```

Inside the container:

```
nslookup nginx-service

wget -qO- http://nginx-service
```

### **Step 5: Test locally**

```
kubectl port-forward svc/nginx-service 8080:80
```

```
curl http://localhost:8080
```

Run the curl command in another terminal.

## **Scenario 6: Worker node is NotReady**

```
kubectl get nodes -o wide

kubectl describe node learning-worker

kubectl get pods -A -o wide

kubectl get events -A

kubectl top nodes
```

For your KIND environment:

```
docker ps

docker logs learning-worker

docker exec -it learning-worker bash
```

For a regular Linux Kubernetes worker node using systemd and containerd:

```
systemctl status kubelet

journalctl -u kubelet -n 100

systemctl status containerd

df -h

free -m

uptime
```

Possible causes include disk pressure, memory pressure, kubelet failure, container runtime failure and network connectivity issues.

## **Scenario 7: Kubernetes DNS is not working**

```
kubectl get pods -n kube-system

kubectl get svc -n kube-system

kubectl logs -n kube-system deployment/coredns

kubectl get configmap coredns -n kube-system -o yaml
```

Create a debugging Pod:

```
kubectl run dns-debug \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it -- sh
```

Inside the Pod:

```
nslookup kubernetes.default.svc.cluster.local

nslookup nginx-service.default.svc.cluster.local

cat /etc/resolv.conf
```

Kubernetes Service DNS format:

```
<service-name>.<namespace>.svc.cluster.local
```

This assumes the default cluster domain.

## **Scenario 8: Deployment update failed**

```
kubectl get deployments

kubectl get rs

kubectl get pods

kubectl describe deployment nginx-deployment

kubectl rollout status deployment/nginx-deployment

kubectl rollout history deployment/nginx-deployment
```

Rollback:

```
kubectl rollout undo deployment/nginx-deployment
```

Rollback to a specific revision:

```
kubectl rollout undo deployment/nginx-deployment \
  --to-revision=1
```

Verify:

```
kubectl rollout status deployment/nginx-deployment
```

## **Scenario 9: PersistentVolumeClaim is Pending**

```
kubectl get pvc

kubectl get pv

kubectl get storageclass

kubectl describe pvc <pvc-name>

kubectl get events
```

Check storage capacity, StorageClass configuration, access modes and storage provisioner availability.

## **Scenario 10: Kubernetes application is running slowly**

```
kubectl top pods -A

kubectl top nodes

kubectl describe pod <pod-name>

kubectl logs <pod-name> --tail=100

kubectl get hpa

kubectl get events -A
```

Investigate CPU throttling, memory pressure, insufficient replicas, database performance, network latency and application bottlenecks.

Scaling may help when the application is overloaded:

```
kubectl scale deployment nginx-deployment --replicas=5
```

However, scaling does not automatically fix database or application-level bottlenecks.

# **Part 3: Practical YAML manifests**

## **16. pod.yaml**

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx-standalone
spec:
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
```

## **17. deployment.yaml**

```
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
          image: nginx:alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
```

## **18. service.yaml**

```
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

### **Deploy and verify**

```
kubectl apply -f manifests/

kubectl get pods

kubectl get deployments

kubectl get svc

kubectl rollout status deployment/nginx-deployment

kubectl port-forward svc/nginx-service 8080:80
```

### **Test Kubernetes self-healing**

```
kubectl get pods

kubectl delete pod <deployment-pod-name>

kubectl get pods -w
```

The ReplicaSet automatically creates a replacement Pod to maintain the desired replica count.

# **Part 4: Advanced command shortcuts**

| Shortcut | Full resource name       |
| -------- | ------------------------ |
| `po`     | Pods                     |
| `deploy` | Deployments              |
| `svc`    | Services                 |
| `rs`     | ReplicaSets              |
| `ns`     | Namespaces               |
| `no`     | Nodes                    |
| `cm`     | ConfigMaps               |
| `sa`     | ServiceAccounts          |
| `pv`     | PersistentVolumes        |
| `pvc`    | PersistentVolumeClaims   |
| `hpa`    | HorizontalPodAutoscalers |
| `ds`     | DaemonSets               |
| `sts`    | StatefulSets             |
| `netpol` | NetworkPolicies          |

### **Useful filtering commands**

```
# Filter Pods by label
kubectl get pods -l app=nginx

# Filter Pods by node
kubectl get pods -A \
  --field-selector spec.nodeName=learning-worker

# Find Pods in Pending state
kubectl get pods -A \
  --field-selector status.phase=Pending

# Display only resource names
kubectl get pods -o name

# Display custom columns
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,IP:.status.podIP

# Check permissions
kubectl auth can-i create deployments

# Check logs from a specific container
kubectl logs <pod-name> -c <container-name>

# Check logs from the last 30 minutes
kubectl logs <pod-name> --since=30m

# Check recent logs
kubectl logs <pod-name> --tail=100
```

### **Create a kubectl alias on macOS**

```
echo 'alias k=kubectl' >> ~/.zshrc

source ~/.zshrc
```

Now you can use:

```
k get pods
k get nodes
k get svc
k describe pod nginx
```

# **Part 5: Upload to GitHub**

## **19. Create a local repository**

```
mkdir kubernetes-fundamentals-and-troubleshooting

cd kubernetes-fundamentals-and-troubleshooting

mkdir fundamentals manifests troubleshooting

touch README.md

touch manifests/pod.yaml
touch manifests/deployment.yaml
touch manifests/service.yaml

git init
```

Copy the above commands, explanations and YAML configurations into their respective files.

## **20. GitHub README introduction**

# Kubernetes Fundamentals and Troubleshooting

A comprehensive, hands-on Kubernetes learning repository covering fundamental concepts, essential kubectl commands, YAML manifests, and real-world troubleshooting scenarios.

## Learning Objectives

- Understand Kubernetes architecture and components.
- Manage Pods, Deployments, ReplicaSets and Services.
- Configure Namespaces, ConfigMaps and Secrets.
- Understand Kubernetes networking and storage.
- Implement scaling, rolling updates and rollbacks.
- Troubleshoot application, node and networking failures.
- Prepare for Kubernetes and DevOps technical interviews.

## Technologies Used

- Kubernetes
- Docker
- KIND
- kubectl
- YAML
- Linux
- NGINX

## Troubleshooting Scenarios

- CrashLoopBackOff
- ImagePullBackOff
- Pending Pods
- OOMKilled
- Node NotReady
- Service connectivity issues
- DNS failures
- Deployment failures
- PersistentVolumeClaim issues
- Application performance issues

## Prerequisites

Docker, KIND, kubectl and basic Linux knowledge.

## Disclaimer

This repository is intended for educational and hands-on practice purposes. Review commands before executing them in production environments.

## Author

Rajesh Sonti

Backend Developer | AWS Certified DevOps Engineer – Professional

Learning Cloud, Kubernetes, DevOps and AI Engineering.

## **21. Create .gitignore**

```
.env
.env.*
*.pem
*.key
kubeconfig
kubeconfig.yaml
secrets.yaml
secret.yaml
.DS_Store
```

## **22. Push to GitHub**

Create a new empty repository on [GitHub](https://github.com/new?utm_source=chatgpt.com).

```
git add .

git commit -m "Add Kubernetes fundamentals and troubleshooting guide"

git branch -M main

git remote add origin https://github.com/Rajesh1828/kubernetes-fundamentals-and-troubleshooting.git

git push -u origin main
```

**Repository description:**

Hands-on Kubernetes fundamentals, kubectl commands, YAML manifests, real-world troubleshooting scenarios and DevOps interview preparation.

**GitHub topics:**

kubernetes

devops

kubectl

docker

kind

troubleshooting

linux

aws

yaml

interview-preparation

# **Part 6: Hands-on learning checklist**

### **&#x20;Kubernetes practice tracker**

0/20

0% completed

Create a multi-node Kubernetes cluster

Create and manage Pods

Create Deployments and ReplicaSets

Practise horizontal scaling

Configure ClusterIP and NodePort

Practise Namespaces

Create ConfigMaps and Secrets

Understand PersistentVolumes and PVCs

Perform rolling updates and rollbacks

Test Kubernetes self-healing

Troubleshoot CrashLoopBackOff

Troubleshoot ImagePullBackOff

Troubleshoot Pending Pods

Troubleshoot OOMKilled

Troubleshoot Service connectivity

Troubleshoot DNS failures

Troubleshoot node failures

Configure readiness and liveness probes

Document troubleshooting results

Upload manifests and documentation to GitHub

&#x20;Copy checklist to GitHub README

## **Official reference documentation**

- [Kubernetes kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/quick-reference/?utm_source=chatgpt.com)
- [Kubernetes Troubleshooting](https://kubernetes.io/docs/tasks/debug/?utm_source=chatgpt.com)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/?utm_source=chatgpt.com)
- [KIND Documentation](https://kind.sigs.k8s.io/docs/user/quick-start/?utm_source=chatgpt.com)

**Portfolio tip:** Don't just upload commands. For every troubleshooting scenario, document the problem, commands executed, actual error output, root cause, solution and final verification screenshot. This demonstrates practical Kubernetes troubleshooting skills to recruiters.

The guide assumes a local KIND learning environment with NGINX example workloads. Commands have not been executed against your cluster, and the GitHub repository has not been created or pushed. Replace example resource names with your actual resource names wherever necessary.
