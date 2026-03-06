---
theme: default
paginate: true
---

# 🚀 Introduction to Terraform
**Infrastructure as Code (IaC) for Modern Cloud**

---

## 🎯 What is Terraform?

- **An Open-Source Tool**: Developed by HashiCorp to provision and manage any cloud, infrastructure, or service.
- **Infrastructure as Code (IaC)**: Describe your infrastructure using a high-level configuration language (HCL - HashiCorp Configuration Language).
- **Declarative Approach**: You define *what* you want the end state to look like, and Terraform figures out *how* to achieve it.
- **Provider Agnostic**: Works across AWS, Azure, GCP, Kubernetes, GitHub, and hundreds of other platforms seamlessly.

---

## 🛠️ Why Do We Need It?

1. **Automation**: Eliminate manual console clicks and human error.
2. **Version Control**: Store your infrastructure in Git. Review, track, and collaborate on changes easily.
3. **Consistency & Reusability**: Deploy the identical environment (Dev, QA, Prod) reliably every single time using *Modules*.
4. **Disaster Recovery**: Re-provision your entire infrastructure in minutes if a disaster strikes.

---

## 💡 How Does it Work? (The Core Architecture)

Terraform uses two main components:
1. **Terraform Core**: Reads the configuration files (`.tf`) and the state file, then builds a "dependency graph" and a plan of execution.
2. **Terraform Providers**: Plugins (like the AWS provider) that actually communicate with the target cloud API to create, update, or delete resources.

```mermaid
graph LR
    Code["Your Code (.tf)"] -->|Reads Config| Core{"Terraform Core"}
    Core -->|Dependency Graph| Provider["AWS/Azure Provider"]
    Provider -->|API Calls| Cloud["Cloud Infrastructure"]
```

`[ Your Code ] --> [ Terraform Core ] --> [ AWS/Azure Providers ] --> [ Cloud APIs ]`

---

## 🆚 Declarative vs Imperative

**Imperative (Scripting/CLI / Ansible)**
* "Fetch an Ubuntu image, boot up an instance, name it 'WebServer', open port 80."
* *Focuses on the steps.*

**Declarative (Terraform)**
* "I need 1 Ubuntu WebServer with port 80 open."
* *Focuses on the end result. If the server is already there, Terraform does nothing. If it's missing, it creates it.*

---

## 🌟 Key Takeaways

- Treats infrastructure the same way developers treat application code.
- Predictable and safe via the **Plan** phase (you see what will happen before it happens).
- Manages the lifecycle of a resource from creation to destruction.

