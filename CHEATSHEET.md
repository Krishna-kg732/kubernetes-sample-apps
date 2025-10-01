# Complete kubectl Commands Reference

## 📑 Quick Navigation Index

### Core Operations
- [Cluster Management](#cluster-management)
  - [Context & Configuration](#context--configuration)
  - [Cluster Information](#cluster-information)
- [Node Operations](#node-operations)
  - [View Nodes](#view-nodes)
  - [Manage Node Labels](#manage-node-labels)
  - [Manage Node Taints](#manage-node-taints)
  - [Node Maintenance](#node-maintenance)
- [Namespace Operations](#namespace-operations)
  - [View Namespaces](#view-namespaces)
  - [Create & Delete Namespaces](#create--delete-namespaces)
  - [Work with Namespaces](#work-with-namespaces)

### Workload Management
- [Pod Operations](#pod-operations)
  - [View Pods](#view-pods)
  - [Create & Run Pods](#create--run-pods)
  - [Manage Pods](#manage-pods)
  - [Pod Logs & Debugging](#pod-logs--debugging)
  - [Pod Status & Events](#pod-status--events)
- [Deployment Operations](#deployment-operations)
  - [View Deployments](#view-deployments)
  - [Create Deployments](#create-deployments)
  - [Manage Deployments](#manage-deployments)
  - [Rollout Management](#rollout-management)
- [Service Operations](#service-operations)
  - [View Services](#view-services)
  - [Create Services](#create-services)
  - [Manage Services](#manage-services)

### Configuration & Storage
- [ConfigMap & Secret Operations](#configmap--secret-operations)
  - [ConfigMaps](#configmaps)
  - [Secrets](#secrets)
- [Persistent Volume Operations](#persistent-volume-operations)
  - [Persistent Volumes (PV)](#persistent-volumes-pv)
  - [Persistent Volume Claims (PVC)](#persistent-volume-claims-pvc)

### Advanced Topics
- [Resource Inspection](#resource-inspection)
  - [Get All Resources](#get-all-resources)
  - [Resource Details](#resource-details)
  - [Resource Usage](#resource-usage)
- [YAML/JSON Operations](#yamljson-operations)
  - [Export Resources](#export-resources)
  - [Apply & Create](#apply--create)
  - [Dry Run](#dry-run)
- [RBAC & Security](#rbac--security)
  - [ServiceAccounts](#serviceaccounts)
  - [Roles & RoleBindings](#roles--rolebindings)
- [Debugging & Troubleshooting](#debugging--troubleshooting)
  - [Debug Pods](#debug-pods)
  - [Network Debugging](#network-debugging)
  - [Logs & Events](#logs--events)
- [Batch Operations](#batch-operations)
  - [Labels](#labels)
  - [Delete Operations](#delete-operations)
  - [Patch Operations](#patch-operations)
- [Monitoring & Metrics](#monitoring--metrics)
  - [Resource Monitoring](#resource-monitoring)
  - [API Resources](#api-resources)

### Utilities & Workflows
- [Utility Commands](#utility-commands)
  - [Help & Documentation](#help--documentation)
  - [Completion](#completion)
  - [Proxy & Dashboard](#proxy--dashboard)
- [Common Workflows](#common-workflows)
  - [Quick Deployment Workflow](#quick-deployment-workflow)
  - [Debugging Workflow](#debugging-workflow)
- [Pro Tips](#pro-tips)
  - [Shortcuts](#shortcuts)
  - [Useful Aliases](#useful-aliases-add-to-powershell-profile)
  - [Watch Commands](#watch-commands)

---

## 🔧 Cluster Management

### Context & Configuration
```bash
# View all contexts (clusters)
kubectl config get-contexts

# View current context
kubectl config current-context

# Switch context (cluster)
kubectl config use-context kind-example-cls-1
kubectl config use-context minikube

# Set default namespace for current context
kubectl config set-context --current --namespace=dev

# View full kubeconfig
kubectl config view

# View current namespace
kubectl config view --minify --output 'jsonpath={..namespace}'

# Get cluster info
kubectl cluster-info
kubectl cluster-info dump
```

[↑ Back to Index](#-quick-navigation-index)

### Cluster Information
```bash
# Get API server address
kubectl cluster-info

# Get cluster version
kubectl version
kubectl version --short

# View cluster components
kubectl get componentstatuses
kubectl get cs
```

[↑ Back to Index](#-quick-navigation-index)

---

## 📦 Node Operations

### View Nodes
```bash
# List all nodes
kubectl get nodes
kubectl get nodes -o wide

# Show node labels
kubectl get nodes --show-labels

# Describe specific node
kubectl describe node <node-name>
kubectl describe node example-cls-1-control-plane

# Get node details in YAML
kubectl get node <node-name> -o yaml

# Get node details in JSON
kubectl get node <node-name> -o json

# View node capacity and allocatable resources
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.capacity.cpu}{"\t"}{.status.capacity.memory}{"\n"}{end}'

# Check node conditions
kubectl get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,REASON:.status.conditions[-1].reason
```

[↑ Back to Index](#-quick-navigation-index)

### Manage Node Labels
```bash
# Add label to node
kubectl label nodes <node-name> environment=production
kubectl label nodes <node-name> workload=cpu-intensive zone=us-east-1

# Update existing label (overwrite)
kubectl label nodes <node-name> environment=staging --overwrite

# Remove label
kubectl label nodes <node-name> environment-

# View nodes by label
kubectl get nodes -l environment=production
kubectl get nodes -l workload=cpu-intensive
```

[↑ Back to Index](#-quick-navigation-index)

### Manage Node Taints
```bash
# Add taint to node
kubectl taint nodes <node-name> key=value:NoSchedule
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule
kubectl taint nodes <node-name> storage=true:NoExecute

# Remove taint (add minus at the end)
kubectl taint nodes <node-name> key=value:NoSchedule-
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule-

# View taints on all nodes
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# View taints on specific node
kubectl describe node <node-name> | grep Taints
```

[↑ Back to Index](#-quick-navigation-index)

### Node Maintenance
```bash
# Cordon node (mark as unschedulable)
kubectl cordon <node-name>

# Uncordon node (mark as schedulable)
kubectl uncordon <node-name>

# Drain node (evict all pods safely)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Edit node configuration
kubectl edit node <node-name>
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🏷️ Namespace Operations

### View Namespaces
```bash
# List all namespaces
kubectl get namespaces
kubectl get ns

# Describe namespace
kubectl describe namespace <namespace-name>

# View namespace in YAML
kubectl get namespace <namespace-name> -o yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Create & Delete Namespaces
```bash
# Create namespace
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace production

# Create namespace from YAML
kubectl create -f namespace.yaml

# Delete namespace (deletes all resources in it!)
kubectl delete namespace dev

# Delete namespace from YAML
kubectl delete -f namespace.yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Work with Namespaces
```bash
# Get resources from specific namespace
kubectl get pods -n kube-system
kubectl get all -n dev
kubectl get services -n production

# Get resources from all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A

# Set default namespace permanently
kubectl config set-context --current --namespace=dev

# View resources across all namespaces with namespace column
kubectl get pods -A -o wide
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🚀 Pod Operations

### View Pods
```bash
# List pods in current namespace
kubectl get pods
kubectl get pods -o wide

# List pods in specific namespace
kubectl get pods -n kube-system

# List all pods in all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A

# Show pod labels
kubectl get pods --show-labels

# Filter pods by label
kubectl get pods -l app=nginx
kubectl get pods -l environment=production,tier=frontend

# Describe pod
kubectl describe pod <pod-name>
kubectl describe pod <pod-name> -n <namespace>

# Get pod YAML
kubectl get pod <pod-name> -o yaml

# Get pod JSON
kubectl get pod <pod-name> -o json

# Watch pods in real-time
kubectl get pods --watch
kubectl get pods -w
```

[↑ Back to Index](#-quick-navigation-index)

### Create & Run Pods
```bash
# Run a simple pod
kubectl run nginx --image=nginx
kubectl run nginx --image=nginx:1.21

# Run pod in specific namespace
kubectl run nginx --image=nginx -n dev

# Run pod with labels
kubectl run nginx --image=nginx --labels="app=web,env=prod"

# Run pod with environment variables
kubectl run nginx --image=nginx --env="ENV=prod" --env="VERSION=1.0"

# Run pod with resource limits
kubectl run nginx --image=nginx --requests='cpu=100m,memory=256Mi' --limits='cpu=200m,memory=512Mi'

# Create pod from YAML
kubectl create -f pod.yaml
kubectl apply -f pod.yaml

# Run interactive pod
kubectl run -it busybox --image=busybox --rm --restart=Never -- sh

# Run pod and expose as service
kubectl run nginx --image=nginx --port=80 --expose
```

[↑ Back to Index](#-quick-navigation-index)

### Manage Pods
```bash
# Delete pod
kubectl delete pod <pod-name>
kubectl delete pod <pod-name> -n <namespace>

# Delete pod forcefully
kubectl delete pod <pod-name> --force --grace-period=0

# Delete pods by label
kubectl delete pods -l app=nginx

# Delete all pods in namespace
kubectl delete pods --all
kubectl delete pods --all -n dev

# Edit pod
kubectl edit pod <pod-name>

# Update pod from YAML
kubectl apply -f pod.yaml
kubectl replace -f pod.yaml

# Restart pod (delete and recreate)
kubectl delete pod <pod-name>
```

[↑ Back to Index](#-quick-navigation-index)

### Pod Logs & Debugging
```bash
# View pod logs
kubectl logs <pod-name>
kubectl logs <pod-name> -n <namespace>

# Follow logs (tail -f)
kubectl logs -f <pod-name>

# View logs from previous crashed container
kubectl logs <pod-name> --previous

# View logs from specific container in multi-container pod
kubectl logs <pod-name> -c <container-name>

# View last 100 lines
kubectl logs <pod-name> --tail=100

# View logs from last 1 hour
kubectl logs <pod-name> --since=1h

# Execute command in pod
kubectl exec <pod-name> -- ls /
kubectl exec <pod-name> -- env

# Interactive shell in pod
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec -it <pod-name> -- /bin/sh

# Execute in specific container
kubectl exec -it <pod-name> -c <container-name> -- /bin/bash

# Copy files to/from pod
kubectl cp <pod-name>:/path/to/file /local/path
kubectl cp /local/path <pod-name>:/path/to/file

# Port forward to pod
kubectl port-forward <pod-name> 8080:80
kubectl port-forward <pod-name> 8080:80 -n <namespace>
```

[↑ Back to Index](#-quick-navigation-index)

### Pod Status & Events
```bash
# Get pod status
kubectl get pod <pod-name> -o jsonpath='{.status.phase}'

# Get pod IP
kubectl get pod <pod-name> -o jsonpath='{.status.podIP}'

# Get pod node assignment
kubectl get pod <pod-name> -o jsonpath='{.spec.nodeName}'

# View pod events
kubectl describe pod <pod-name> | grep Events -A 20
kubectl get events --field-selector involvedObject.name=<pod-name>

# View all events in namespace
kubectl get events
kubectl get events -n <namespace>

# Sort events by timestamp
kubectl get events --sort-by='.lastTimestamp'
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🔄 Deployment Operations

### View Deployments
```bash
# List deployments
kubectl get deployments
kubectl get deploy

# List with replicas info
kubectl get deployments -o wide

# Describe deployment
kubectl describe deployment <deployment-name>

# Get deployment YAML
kubectl get deployment <deployment-name> -o yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Create Deployments
```bash
# Create deployment
kubectl create deployment nginx --image=nginx
kubectl create deployment nginx --image=nginx:1.21 --replicas=3

# Create from YAML
kubectl create -f deployment.yaml
kubectl apply -f deployment.yaml

# Create deployment with port
kubectl create deployment nginx --image=nginx --port=80
```

[↑ Back to Index](#-quick-navigation-index)

### Manage Deployments
```bash
# Scale deployment
kubectl scale deployment <deployment-name> --replicas=5

# Autoscale deployment
kubectl autoscale deployment <deployment-name> --min=2 --max=10 --cpu-percent=80

# Update deployment image
kubectl set image deployment/<deployment-name> nginx=nginx:1.22

# Edit deployment
kubectl edit deployment <deployment-name>

# Delete deployment
kubectl delete deployment <deployment-name>

# Delete all deployments
kubectl delete deployments --all
```

[↑ Back to Index](#-quick-navigation-index)

### Rollout Management
```bash
# View rollout status
kubectl rollout status deployment/<deployment-name>

# View rollout history
kubectl rollout history deployment/<deployment-name>

# View specific revision
kubectl rollout history deployment/<deployment-name> --revision=2

# Undo rollout (rollback)
kubectl rollout undo deployment/<deployment-name>

# Rollback to specific revision
kubectl rollout undo deployment/<deployment-name> --to-revision=2

# Pause rollout
kubectl rollout pause deployment/<deployment-name>

# Resume rollout
kubectl rollout resume deployment/<deployment-name>

# Restart deployment (rolling restart)
kubectl rollout restart deployment/<deployment-name>
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🌐 Service Operations

### View Services
```bash
# List services
kubectl get services
kubectl get svc

# List with more details
kubectl get services -o wide

# Describe service
kubectl describe service <service-name>

# Get service YAML
kubectl get service <service-name> -o yaml

# Get service endpoints
kubectl get endpoints <service-name>
```

[↑ Back to Index](#-quick-navigation-index)

### Create Services
```bash
# Expose deployment as service
kubectl expose deployment nginx --port=80 --target-port=80
kubectl expose deployment nginx --port=80 --target-port=80 --type=NodePort
kubectl expose deployment nginx --port=80 --target-port=80 --type=LoadBalancer

# Expose pod as service
kubectl expose pod nginx --port=80 --name=nginx-service

# Create service from YAML
kubectl create -f service.yaml
kubectl apply -f service.yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Manage Services
```bash
# Edit service
kubectl edit service <service-name>

# Delete service
kubectl delete service <service-name>

# Delete all services
kubectl delete services --all

# Port forward to service
kubectl port-forward service/<service-name> 8080:80
```

[↑ Back to Index](#-quick-navigation-index)

---

## 📝 ConfigMap & Secret Operations

### ConfigMaps
```bash
# Create configmap from literal values
kubectl create configmap <name> --from-literal=key1=value1 --from-literal=key2=value2

# Create from file
kubectl create configmap <name> --from-file=path/to/file

# Create from directory
kubectl create configmap <name> --from-file=path/to/directory/

# Create from env file
kubectl create configmap <name> --from-env-file=path/to/.env

# List configmaps
kubectl get configmaps
kubectl get cm

# Describe configmap
kubectl describe configmap <name>

# View configmap data
kubectl get configmap <name> -o yaml

# Edit configmap
kubectl edit configmap <name>

# Delete configmap
kubectl delete configmap <name>
```

[↑ Back to Index](#-quick-navigation-index)

### Secrets
```bash
# Create generic secret
kubectl create secret generic <name> --from-literal=username=admin --from-literal=password=secret

# Create from file
kubectl create secret generic <name> --from-file=path/to/file

# Create docker registry secret
kubectl create secret docker-registry <name> --docker-server=<server> --docker-username=<username> --docker-password=<password>

# Create TLS secret
kubectl create secret tls <name> --cert=path/to/cert.crt --key=path/to/key.key

# List secrets
kubectl get secrets

# Describe secret (won't show values)
kubectl describe secret <name>

# View secret data (base64 encoded)
kubectl get secret <name> -o yaml

# Decode secret value
kubectl get secret <name> -o jsonpath='{.data.password}' | base64 --decode

# Edit secret
kubectl edit secret <name>

# Delete secret
kubectl delete secret <name>
```

[↑ Back to Index](#-quick-navigation-index)

---

## 💾 Persistent Volume Operations

### Persistent Volumes (PV)
```bash
# List persistent volumes
kubectl get pv
kubectl get persistentvolumes

# Describe PV
kubectl describe pv <pv-name>

# Get PV YAML
kubectl get pv <pv-name> -o yaml

# Delete PV
kubectl delete pv <pv-name>
```

[↑ Back to Index](#-quick-navigation-index)

### Persistent Volume Claims (PVC)
```bash
# List PVCs
kubectl get pvc
kubectl get persistentvolumeclaims

# List PVCs in specific namespace
kubectl get pvc -n <namespace>

# Describe PVC
kubectl describe pvc <pvc-name>

# Get PVC YAML
kubectl get pvc <pvc-name> -o yaml

# Delete PVC
kubectl delete pvc <pvc-name>

# Create PVC from YAML
kubectl apply -f pvc.yaml
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🔍 Resource Inspection

### Get All Resources
```bash
# Get all resources in namespace
kubectl get all
kubectl get all -n <namespace>

# Get all resources in all namespaces
kubectl get all -A

# Get specific resource types
kubectl get pods,services,deployments
kubectl get pods,svc,deploy -n <namespace>
```

[↑ Back to Index](#-quick-navigation-index)

### Resource Details
```bash
# Describe any resource
kubectl describe <resource-type> <resource-name>
kubectl describe pod nginx
kubectl describe service nginx
kubectl describe node node-1

# Get resource in different formats
kubectl get <resource> <name> -o yaml
kubectl get <resource> <name> -o json
kubectl get <resource> <name> -o wide
kubectl get <resource> <name> -o name

# Get specific field using jsonpath
kubectl get pod <pod-name> -o jsonpath='{.status.podIP}'
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'

# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

[↑ Back to Index](#-quick-navigation-index)

### Resource Usage
```bash
# View node resource usage
kubectl top nodes

# View pod resource usage
kubectl top pods
kubectl top pods -n <namespace>

# View pod resource usage sorted
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory

# View container resource usage
kubectl top pod <pod-name> --containers
```

[↑ Back to Index](#-quick-navigation-index)

---

## 📋 YAML/JSON Operations

### Export Resources
```bash
# Export resource to YAML
kubectl get pod <pod-name> -o yaml > pod.yaml
kubectl get deployment <name> -o yaml > deployment.yaml

# Export without cluster-specific info
kubectl get pod <pod-name> -o yaml --export > pod.yaml

# Export all resources
kubectl get all -o yaml > all-resources.yaml

# Export from specific namespace
kubectl get all -n dev -o yaml > dev-resources.yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Apply & Create
```bash
# Apply YAML file
kubectl apply -f file.yaml
kubectl apply -f directory/

# Apply from URL
kubectl apply -f https://example.com/resource.yaml

# Create from YAML
kubectl create -f file.yaml

# Delete from YAML
kubectl delete -f file.yaml

# Replace resource
kubectl replace -f file.yaml
kubectl replace --force -f file.yaml
```

[↑ Back to Index](#-quick-navigation-index)

### Dry Run
```bash
# Dry run (see what would be created without creating)
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml

# Generate YAML without creating
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > deployment.yaml
kubectl expose deployment nginx --port=80 --dry-run=client -o yaml > service.yaml

# Server-side dry run
kubectl apply -f file.yaml --dry-run=server
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🔐 RBAC & Security

### ServiceAccounts
```bash
# List service accounts
kubectl get serviceaccounts
kubectl get sa

# Create service account
kubectl create serviceaccount <name>

# Describe service account
kubectl describe serviceaccount <name>

# Delete service account
kubectl delete serviceaccount <name>
```

[↑ Back to Index](#-quick-navigation-index)

### Roles & RoleBindings
```bash
# List roles
kubectl get roles
kubectl get clusterroles

# Create role
kubectl create role <name> --verb=get,list --resource=pods

# Create cluster role
kubectl create clusterrole <name> --verb=get,list --resource=pods

# Create role binding
kubectl create rolebinding <name> --role=<role-name> --serviceaccount=<namespace>:<sa-name>

# Create cluster role binding
kubectl create clusterrolebinding <name> --clusterrole=<role-name> --serviceaccount=<namespace>:<sa-name>

# List role bindings
kubectl get rolebindings
kubectl get clusterrolebindings

# Describe role binding
kubectl describe rolebinding <name>

# Check permissions
kubectl auth can-i create pods
kubectl auth can-i create pods --as=<user>
kubectl auth can-i create pods --as=system:serviceaccount:<namespace>:<sa-name>
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🐛 Debugging & Troubleshooting

### Debug Pods
```bash
# Run debug pod
kubectl run debug --image=busybox -it --rm --restart=Never -- sh

# Debug with specific tools
kubectl run debug --image=nicolaka/netshoot -it --rm --restart=Never -- sh

# Attach to running pod
kubectl attach <pod-name> -it

# Get pod events
kubectl get events --field-selector involvedObject.name=<pod-name>

# Check pod conditions
kubectl get pod <pod-name> -o jsonpath='{.status.conditions[*].type}'
```

[↑ Back to Index](#-quick-navigation-index)

### Network Debugging
```bash
# Test DNS resolution
kubectl run dnsutils --image=tutum/dnsutils -it --rm --restart=Never -- nslookup kubernetes.default

# Test connectivity
kubectl run curl --image=curlimages/curl -it --rm --restart=Never -- curl http://service-name

# Port forward for debugging
kubectl port-forward <pod-name> 8080:80
kubectl port-forward service/<service-name> 8080:80
```

[↑ Back to Index](#-quick-navigation-index)

### Logs & Events
```bash
# View all events
kubectl get events --sort-by='.lastTimestamp'
kubectl get events -A --sort-by='.lastTimestamp'

# View events for specific resource
kubectl get events --field-selector involvedObject.name=<pod-name>

# View cluster-wide events
kubectl get events -A

# Stream logs from multiple pods
kubectl logs -l app=nginx --all-containers=true --follow

# View logs from all pods in deployment
kubectl logs deployment/<deployment-name> --all-containers=true
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🔄 Batch Operations

### Labels
```bash
# Label multiple resources
kubectl label pods --all environment=production
kubectl label nodes --all zone=us-east-1

# Remove label from all resources
kubectl label pods --all environment-

# Select and label
kubectl label pods -l app=nginx tier=frontend
```

[↑ Back to Index](#-quick-navigation-index)

### Delete Operations
```bash
# Delete all pods
kubectl delete pods --all

# Delete all in namespace
kubectl delete all --all -n <namespace>

# Delete by label
kubectl delete pods -l app=nginx
kubectl delete deployments -l app=nginx

# Delete multiple resource types
kubectl delete pods,services,deployments --all

# Force delete
kubectl delete pod <pod-name> --grace-period=0 --force
```

[↑ Back to Index](#-quick-navigation-index)

### Patch Operations
```bash
# Patch resource
kubectl patch pod <pod-name> -p '{"spec":{"containers":[{"name":"nginx","image":"nginx:1.22"}]}}'

# Patch with file
kubectl patch deployment <name> --patch-file patch.yaml

# JSON patch
kubectl patch pod <pod-name> --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"nginx:1.22"}]'
```

[↑ Back to Index](#-quick-navigation-index)

---

## 📊 Monitoring & Metrics

### Resource Monitoring
```bash
# Top nodes (CPU/Memory)
kubectl top nodes

# Top pods
kubectl top pods
kubectl top pods -A
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory

# Top pods with containers
kubectl top pods --containers

# Continuous monitoring
watch kubectl top nodes
watch kubectl top pods
```

[↑ Back to Index](#-quick-navigation-index)

### API Resources
```bash
# List all API resources
kubectl api-resources

# List API resources with short names
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false

# Get API versions
kubectl api-versions

# Explain resource
kubectl explain pod
kubectl explain pod.spec
kubectl explain pod.spec.containers
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🛠️ Utility Commands

### Help & Documentation
```bash
# Get help
kubectl help
kubectl <command> --help

# Explain resource fields
kubectl explain pod
kubectl explain deployment.spec

# Show version
kubectl version
kubectl version --client
```

[↑ Back to Index](#-quick-navigation-index)

### Completion
```bash
# Setup bash completion (Linux/Mac)
source <(kubectl completion bash)

# Setup PowerShell completion (Windows)
kubectl completion powershell | Out-String | Invoke-Expression

# Setup zsh completion
source <(kubectl completion zsh)
```

[↑ Back to Index](#-quick-navigation-index)

### Proxy & Dashboard
```bash
# Start kubectl proxy
kubectl proxy
kubectl proxy --port=8080

# Access dashboard
kubectl proxy
# Then open: http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🎯 Common Workflows

### Quick Deployment Workflow
```bash
# 1. Create namespace
kubectl create namespace myapp

# 2. Set as default
kubectl config set-context --current --namespace=myapp

# 3. Create deployment
kubectl create deployment myapp --image=nginx:latest --replicas=3

# 4. Expose as service
kubectl expose deployment myapp --port=80 --type=LoadBalancer

# 5. Check status
kubectl get all
kubectl get pods -w

# 6. View logs
kubectl logs -l app=myapp --tail=50 -f

# 7. Scale
kubectl scale deployment myapp --replicas=5

# 8. Update image
kubectl set image deployment/myapp nginx=nginx:1.22

# 9. Check rollout
kubectl rollout status deployment/myapp
```

[↑ Back to Index](#-quick-navigation-index)

### Debugging Workflow
```bash
# 1. Check pod status
kubectl get pods
kubectl describe pod <pod-name>

# 2. Check logs
kubectl logs <pod-name>
kubectl logs <pod-name> --previous

# 3. Check events
kubectl get events --sort-by='.lastTimestamp'

# 4. Execute in pod
kubectl exec -it <pod-name> -- /bin/bash

# 5. Test networking
kubectl run curl --image=curlimages/curl -it --rm -- curl http://service-name

# 6. Check resources
kubectl top pods
kubectl top nodes
```

[↑ Back to Index](#-quick-navigation-index)

---

## 💡 Pro Tips

### Shortcuts
```bash
# Short names
kubectl get po          # pods
kubectl get svc         # services
kubectl get deploy      # deployments
kubectl get rs          # replicasets
kubectl get ns          # namespaces
kubectl get no          # nodes
kubectl get cm          # configmaps
kubectl get pv          # persistentvolumes
kubectl get pvc         # persistentvolumeclaims

# Combine short names
kubectl get po,svc,deploy

# All namespaces shorthand
kubectl get pods -A
```

[↑ Back to Index](#-quick-navigation-index)

### Useful Aliases (Add to PowerShell Profile)
```powershell
function k { kubectl $args }
function kgp { kubectl get pods $args }
function kgs { kubectl get services $args }
function kgd { kubectl get deployments $args }
function kgn { kubectl get nodes $args }
function kdp { kubectl describe pod $args }
function kl { kubectl logs $args }
function ke { kubectl exec -it $args }
function kaf { kubectl apply -f $args }
function kdel { kubectl delete $args }
```

[↑ Back to Index](#-quick-navigation-index)

### Watch Commands
```bash
# Watch pods
kubectl get pods -w

# Watch with refresh
watch kubectl get pods

# Watch multiple resources
watch kubectl get pods,svc,deploy
```

[↑ Back to Index](#-quick-navigation-index)

---

## 🔍 Search Tips

Use **Ctrl+F** (or **Cmd+F** on Mac) to quickly search for:
- Specific commands (e.g., "create deployment")
- Resource types (e.g., "pod", "service", "configmap")
- Operations (e.g., "delete", "scale", "rollout")
- Flags (e.g., "--dry-run", "-o yaml",
