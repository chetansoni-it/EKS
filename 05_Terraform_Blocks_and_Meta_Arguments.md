---
theme: default
paginate: true
---

# 🧱 Terraform Blocks & Meta-Arguments
**The Grammar of HashiCorp Configuration Language (HCL)**

---

## 🏗️ 1. The `provider` Block
**What it does:** Configures the plugins that Terraform uses to interact with cloud providers, SaaS providers, and other APIs.

Without a provider block, Terraform doesn't know how to authenticate or communicate with the target system (like AWS, Azure, or Kubernetes).

### 📝 Example: Kubernetes Provider
```hcl
provider "kubernetes" {
  host                   = aws_eks_cluster.eks_cluster.endpoint
  cluster_ca_certificate = base64decode(aws_eks_cluster.eks_cluster.certificate_authority[0].data)
  
  exec {
    api_version = "client.authentication.k8s.io/v1beta1"
    command     = "aws"
    args        = ["eks", "get-token", "--cluster-name", aws_eks_cluster.eks_cluster.name]
  }
}
```

---

## 📦 2. The `resource` Block
**What it does:** The most important block! It declares a piece of infrastructure you want to *create, update, or delete*.

A resource block requires two strings: the **resource type** (e.g., `kubernetes_service_v1`) and the **resource name** (your local identifier).

### 📝 Example: Creating a Kubernetes Service
```hcl
resource "kubernetes_service_v1" "my_app_service" {
  metadata {
    name = "my-nginx-service"
  }
  spec {
    selector = {
      app = "nginx"
    }
    port {
      port        = 80
      target_port = 80
    }
    type = "LoadBalancer"
  }
}
```

---

## 🔍 3. The `data` Block (Data Sources)
**What it does:** Allows Terraform to *read* information defined outside of Terraform, or computed by a separate Terraform configuration. It does **not** create infrastructure, it only queries it.

### 📝 Example: Fetching an existing AWS IAM Policy
```hcl
data "aws_iam_policy" "ebs_csi_policy" {
  arn = "arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy"
}

# Now you can attach this existing data/policy elsewhere:
resource "aws_iam_role_policy_attachment" "ebs_csi_attach" {
  role       = aws_iam_role.eks_node_role.name
  policy_arn = data.aws_iam_policy.ebs_csi_policy.arn
}
```

---

## 📤 4. The `output` Block
**What it does:** Exports values from your Terraform configuration to the console output after a successful `apply`. Very useful for getting endpoints, IP addresses, or IDs to use elsewhere securely.

### 📝 Example: Outputting an EKS Cluster Endpoint
```hcl
output "cluster_endpoint" {
  description = "Endpoint for EKS control plane"
  value       = aws_eks_cluster.eks_cluster.endpoint
}

output "load_balancer_ip" {
  description = "The public endpoint for our application"
  value       = kubernetes_service_v1.my_app_service.status.0.load_balancer.0.ingress.0.hostname
}
```

---

## 🔗 5. Meta-Argument: `depends_on`
**What it does:** Terraform usually figures out dependencies automatically based on references. However, sometimes resources have *hidden* dependencies. `depends_on` forces Terraform to wait for a requested resource to be created completely before proceeding with the current resource.

### 📝 Example: Waiting for an IAM Role Policy
```hcl
    resource "aws_eks_node_group" "private_nodes" {
  cluster_name    = aws_eks_cluster.eks_cluster.name
  node_group_name = "private-nodes"
  node_role_arn   = aws_iam_role.nodes.arn
  # ... other configs ...

  # Explicit dependency: Ensure the IAM policies are fully attached 
  # to the role BEFORE trying to boot up the EC2 worker nodes!
  depends_on = [
    aws_iam_role_policy_attachment.nodes_amazon_eks_worker_node_policy,
    aws_iam_role_policy_attachment.nodes_amazon_eks_cni_policy
  ]
}
```

---

## 📊 Visualizing Block Relationships

```mermaid
graph TD
    classDef default fill:#1e1e1e,stroke:#cccccc,stroke-width:2px,color:#ffffff
    classDef highlight fill:#2A5D84,stroke:#5DA5D9,stroke-width:2px,color:#ffffff
    
    Data[data block] -->|Reads existing state/info| Resource[resource block]
    Provider[provider block] -.->|Authenticates| Resource
    Provider -.->|Authenticates| Data
    Resource -->|Creates new infra & pushes to| Output[output block]
    Resource2[resource block] -.->|Waits for via depends_on| Resource
    
    class Provider,Data,Resource,Resource2,Output highlight
```
