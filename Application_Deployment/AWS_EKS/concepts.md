# Amazon EKS: Concepts to Master

Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes service. AWS manages the Kubernetes control plane; you manage worker capacity, applications, networking, security, and operations.

## 1. Kubernetes foundations

| Concept | Short explanation |
|---|---|
| Cluster | A Kubernetes environment containing a control plane and worker nodes. |
| Control plane | Kubernetes API server, scheduler, controllers, and data store. In EKS, AWS operates it. |
| Node | Compute resource that runs pods; commonly an EC2 instance or Fargate task. |
| Pod | Smallest deployable unit; one or more containers sharing network and storage. |
| Deployment | Maintains the desired number and version of pod replicas. |
| Service | Stable network endpoint that exposes a group of pods. |
| Namespace | Logical partition for organizing and isolating resources. |
| Manifest | YAML definition of the desired Kubernetes state. |
| `kubectl` | CLI used to inspect and change Kubernetes resources. |

## 2. EKS architecture and cluster setup

| Concept | Short explanation |
|---|---|
| EKS cluster | AWS-managed control plane connected to your VPC. |
| API endpoint | URL used by `kubectl`; it can be public, private, or both. |
| Availability Zones | Spread subnets and nodes across multiple AZs for resilience. |
| Managed node group | EC2 worker nodes whose provisioning and lifecycle are managed by EKS. |
| Self-managed nodes | EC2 workers that you provision and maintain yourself. |
| EKS Auto Mode | AWS-managed automation for compute, networking, and storage operations. |
| Fargate | Serverless pod compute; useful when node management is undesirable. |
| Bottlerocket | Minimal, security-focused OS optimized for container hosts. |
| Add-on | AWS-supported component such as VPC CNI, CoreDNS, or kube-proxy. |

## 3. Networking

| Concept | Short explanation |
|---|---|
| VPC and subnets | Pods and nodes use VPC networking and subnet IP addresses. |
| Amazon VPC CNI | EKS networking plugin that assigns VPC IPs to pods. |
| Security group | Stateful firewall controlling traffic to nodes, control plane, and load balancers. |
| Network ACL | Subnet-level stateless traffic filter. |
| CoreDNS | Resolves Kubernetes service and pod names. |
| Service types | `ClusterIP` (internal), `NodePort`, and `LoadBalancer` (AWS load balancer). |
| AWS Load Balancer Controller | Creates ALB/NLB resources from Kubernetes Ingress and Service objects. |
| Ingress | HTTP/HTTPS routing rules for services. |
| Network policy | Rules restricting pod-to-pod traffic; choose a supported enforcement engine. |
| Private cluster access | Keeps the API endpoint private and reaches AWS services through VPC endpoints/NAT. |

## 4. Identity and security

| Concept | Short explanation |
|---|---|
| IAM | AWS authorization system for users, roles, and AWS API actions. |
| Kubernetes RBAC | Grants Kubernetes API permissions through Roles and RoleBindings. |
| EKS access entries | Modern way to map IAM principals to Kubernetes access policies. |
| Pod Identity | Associates an IAM role with pods without distributing AWS credentials. |
| IRSA | IAM Roles for Service Accounts; the established OIDC-based pod identity method. |
| Least privilege | Grant only the permissions required by each principal and workload. |
| Secrets | Store sensitive values carefully; use Kubernetes Secrets and preferably AWS Secrets Manager or Parameter Store with encryption. |
| KMS encryption | Encrypts EKS secrets and other data using AWS Key Management Service. |
| Audit logs | EKS control-plane logs help investigate API, authenticator, and security events. |
| Image security | Scan, sign, restrict, and pull images from trusted ECR repositories. |

## 5. Storage

| Concept | Short explanation |
|---|---|
| Ephemeral storage | Data tied to a pod or node and lost when the workload is replaced. |
| PersistentVolume (PV) | Cluster storage resource provisioned for durable data. |
| PersistentVolumeClaim (PVC) | A workload's request for storage. |
| StorageClass | Defines how storage is dynamically provisioned. |
| EBS CSI driver | Provides block storage for single-node-attached volumes. |
| EFS CSI driver | Provides shared, elastic file storage for multiple pods. |
| Access mode | Describes whether a volume is mounted by one or many nodes. |
| Snapshot and backup | Protect persistent data and test restoration, not just backup creation. |

## 6. Workloads and delivery

| Concept | Short explanation |
|---|---|
| ConfigMap | Non-sensitive configuration consumed by a workload. |
| Secret | Sensitive configuration; protect access and encryption. |
| StatefulSet | Runs stateful pods with stable identity and storage. |
| DaemonSet | Runs a pod on selected nodes, often for agents. |
| Job/CronJob | Runs one-time or scheduled tasks. |
| Helm | Packages and templates Kubernetes applications as charts. |
| Kustomize | Customizes YAML without templates. |
| GitOps | Git is the desired-state source; a controller reconciles the cluster. |
| ECR | AWS container registry for storing and scanning images. |
| Rolling update | Gradually replaces old pods to reduce downtime. |
| Blue/green or canary | Releases a version gradually or beside the existing version to reduce risk. |

## 7. Scaling, reliability, and operations

| Concept | Short explanation |
|---|---|
| Requests and limits | Guide scheduling and cap CPU/memory usage. Set them deliberately. |
| HPA | Horizontal Pod Autoscaler changes pod count from metrics. |
| VPA | Vertical Pod Autoscaler recommends or changes resource sizing. |
| Cluster Autoscaler | Adjusts node groups based on pending or unused pods. |
| Karpenter | Provisions right-sized EC2 capacity from workload requirements. |
| Probes | Liveness restarts unhealthy containers; readiness controls traffic; startup protects slow starters. |
| Pod disruption budget | Limits voluntary simultaneous pod disruptions. |
| Taints and tolerations | Keep workloads on appropriate nodes. |
| Affinity and topology spread | Control placement for performance and high availability. |
| Drain and upgrade | Safely evict pods before node maintenance or Kubernetes upgrades. |
| Multi-AZ design | Distribute nodes, replicas, and storage appropriately across AZs. |

## 8. Observability and troubleshooting

| Concept | Short explanation |
|---|---|
| Metrics | Measure health and capacity with CloudWatch, Prometheus, or another backend. |
| Logs | Collect application, container, node, and control-plane logs. |
| Traces | Follow a request across services to locate latency and failures. |
| Events | Kubernetes events often reveal scheduling, image, or probe problems. |
| `kubectl describe` | Shows resource state, conditions, and useful events. |
| `kubectl logs` | Displays container output; inspect previous logs after a restart. |
| `kubectl exec` | Runs diagnostic commands inside a running container. |
| Common checks | Verify pod status, events, selectors, endpoints, DNS, security groups, IAM, and resource limits. |

## 9. Cost and governance

| Concept | Short explanation |
|---|---|
| Cost drivers | Control-plane fees, EC2/Fargate, EBS/EFS, load balancers, NAT gateways, and data transfer. |
| Right-sizing | Match requests, limits, instance types, and replicas to actual usage. |
| Capacity strategy | Combine managed nodes, Spot capacity, and on-demand capacity according to workload tolerance. |
| Tags and labels | Track ownership, environment, and cost allocation. |
| Quotas | Prevent a namespace or team from consuming unlimited resources. |
| Policy as code | Automate standards for security, images, labels, and resource settings. |

## Recommended learning path

1. Learn Kubernetes pods, deployments, services, YAML, namespaces, and `kubectl`.
2. Build an EKS cluster across multiple AZs and deploy a sample application.
3. Master VPC CNI, load balancing, DNS, security groups, and IAM/RBAC.
4. Add EBS/EFS storage, secrets, probes, and resource requests.
5. Configure logging, metrics, autoscaling, upgrades, backups, and disaster recovery.
6. Practice GitOps, policy, cost optimization, and incident troubleshooting.

### Practical success checklist

- Workloads have requests, limits, readiness, and liveness probes.
- Nodes and replicas are distributed across AZs.
- Pods use least-privilege IAM roles and images come from trusted ECR repositories.
- The API endpoint, secrets, network policies, and security groups are intentionally configured.
- Monitoring, alerts, backups, upgrade plans, and tested recovery procedures exist.