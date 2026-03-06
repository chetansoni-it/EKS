---
theme: default
paginate: true
---

# 🚢 Spinning up AWS EKS via Terraform
**Understanding the 40+ Resources Behind an EKS Cluster**

---

## ☸️ What is Amazon EKS?

**Amazon Elastic Kubernetes Service (EKS)** is a managed service that makes it easy to run Kubernetes on AWS without needing to stand up or maintain your own Kubernetes control plane.

When creating EKS via the AWS Management Console, a lot of magic happens in the background. However, when using **Terraform (Infrastructure as Code)**, you must explicitly declare the underlying infrastructure. 

This is why a robust EKS cluster requires approximately **41 to 43 distinct AWS resources**.

```mermaid
graph TB
    subgraph AWS Account
        IAM["IAM Roles & Policies"]
        
        subgraph VPC [Custom VPC Infrastructure]
            IGW["Internet Gateway"]
            NAT["NAT Gateway"]
            
            subgraph Public Subnets
                PubSub["Public Subnet (ALB, NAT)"]
            end
            
            subgraph Private Subnets
                PrivSub["Private Subnet"]
                Nodes["EKS Node Group (Worker Nodes)"]
                PrivSub --- Nodes
            end
            
            IGW --- PubSub
            PubSub --- NAT
            NAT --- PrivSub
        end
        
        subgraph EKS [Amazon EKS]
            CP(("Managed Control Plane"))
            Addons["CoreDNS, VPC CNI, Kube-Proxy"]
        end
        
        CP <-->|Secured via Security Groups| Nodes
        IAM -.->|Permissions| CP
        IAM -.->|Permissions| Nodes
    end
```

---

## 🤔 Why so many resources? (The 40+ Breakdown)

An EKS deployment is not just a `aws_eks_cluster` block. It requires a highly available network architecture, strict security scaffolding, IAM roles, and compute node groups. 

Let's break down these 40+ resources categorically.

---

## 🌐 1. Network Infrastructure (~20 Resources)

EKS requires a secure Virtual Private Cloud (VPC), highly available across multiple Availability Zones, with public and private subnets.

- **1 x VPC**: The foundational network (`aws_vpc`).
- **1 x Internet Gateway**: For outside internet access (`aws_internet_gateway`).
- **6 x Subnets**: E.g., 3 Public Subnets and 3 Private Subnets (`aws_subnet`). EKS needs at least 2 AZs.
- **1 x NAT Gateway**: To allow private nodes to reach the internet for updates (`aws_nat_gateway`).
- **1 x Elastic IP**: Fixed IP for the NAT Gateway (`aws_eip`).
- **4 x Route Tables**: 1 Public RT, 3 Private RTs (`aws_route_table`).
- **6 x Route Table Associations**: Linking the 6 subnets to their respective route tables (`aws_route_table_association`).

*Running Count: ~20 Resources*

---

## 🔐 2. Security & IAM (~14 Resources)

Both the EKS Control Plane and the Worker Nodes need specific permissions to talk to EC2, load balancers, and container registries.

- **2 x IAM Roles**: One for the Cluster, one for the Node Group (`aws_iam_role`).
- **5 x IAM Policy Attachments**: 
  - *Cluster:* `AmazonEKSClusterPolicy`, `AmazonEKSVPCResourceController`
  - *Nodes:* `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`
- **2 x Security Groups**: Restrict traffic between the Control Plane and Worker Nodes (`aws_security_group`).
- **4 x Security Group Rules**: Ingress and Egress networking rules (`aws_security_group_rule`).
- **1 x OIDC Provider**: Allows Kubernetes Pods to assume AWS IAM Roles securely (IRSA) (`aws_iam_openid_connect_provider`).

*Running Count: 20 + 14 = 34 Resources*

---

## 🖥️ 3. EKS Compute & Addons (~8 Resources)

Finally, we instantiate the Kubernetes components themselves.

- **1 x EKS Cluster**: The managed Control Plane (`aws_eks_cluster`).
- **1 x EKS Node Group**: The underlying EC2 instances running your pods (`aws_eks_node_group`).
- **1 x CloudWatch Log Group**: For auditing control plane logs (`aws_cloudwatch_log_group`).
- **3+ x EKS Addons**: Essential default add-ons (`aws_eks_addon`):
  1. `vpc-cni` (Kubernetes Pod Networking)
  2. `coredns` (Internal Cluster DNS)
  3. `kube-proxy` (Network routing rules)
- **1 x TLS Certificate Data**: Capturing the TLS certificates to communicate with the OIDC provider (`data.tls_certificate`).

*Total Count: 34 + 8 = 42 Resources*

---

## 💡 Summary: The Power of modules

Creating 42 individual resources in pure HCL can be overwhelming. 

**Best Practice:** Use the official community `terraform-aws-modules/eks/aws` and `terraform-aws-modules/vpc/aws` modules to abstract this complexity. 

These modules compress the ~42 resources into a clean, reusable block of code while ensuring you follow AWS well-architected best practices, automatically generating the routes, roles, and security groups in the background!
