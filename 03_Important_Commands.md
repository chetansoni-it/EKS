---
theme: default
paginate: true
---

# ⚙️ Important Terraform Commands
**The Daily Toolkit of a DevOps Engineer**

---

## 🔄 The Core Workflow

Terraform follows a standard lifecycle for managing infrastructure:
**Write -> Init -> Plan -> Apply -> Destroy**

Let's break down the essential commands used in your daily operations.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Code: Write HCL
    Code --> Init: terraform init
    Init --> Plan: terraform plan
    Plan --> Apply: terraform apply
    Apply --> Code: Iterate
    Apply --> Destroy: terraform destroy
    Destroy --> [*]
```

---

## 1️⃣ `terraform init` (The Setup)

**What it does:** Initializes the working directory containing Terraform configuration files.
**When to use:** The very first command you run in a new project, or after adding a new provider/module.

```bash
$ terraform init

Initializing the backend...
Initializing provider plugins...
Terraform has been successfully initialized!
```
*Behind the scenes: It downloads providers into the `.terraform/` folder.*

---

## 2️⃣ `terraform plan` (The Dry Run)

**What it does:** Creates an execution plan. It looks at your code, looks at the state file, and tells you exactly what it *will* do when applied, without actually making any changes.
**When to use:** ALWAYS before applying. It is your safety net.

```bash
$ terraform plan

Terraform will perform the following actions:
  + create aws_instance.web
Plan: 1 to add, 0 to change, 0 to destroy.
```

---

## 3️⃣ `terraform apply` (The Execution)

**What it does:** Executes the actions proposed in the `terraform plan`. It builds the infrastructure!
**When to use:** Once you have reviewed the plan and ensure it is correct.

```bash
$ terraform apply

Do you want to perform these actions?
  Enter a value: yes

aws_instance.web: Creating...
aws_instance.web: Creation complete after 30s
Apply complete!
```
*Tip: You can use `terraform apply -auto-approve` in CI/CD pipelines to bypass the "yes" prompt.*

---

## 4️⃣ `terraform destroy` (The Teardown)

**What it does:** Deletes all resources managed by your Terraform configuration.
**When to use:** When you are done with the environment (e.g., tearing down a Dev environment over the weekend to save costs).

```bash
$ terraform destroy
Plan: 0 to add, 0 to change, 1 to destroy.
```
*Warning: This is destructive! It asks for confirmation before proceeding.*

---

## 🧹 Day-to-Day Maintenance Commands

Aside from the core workflow, these commands keep your code clean and healthy:

1. **`terraform validate`**: Checks if your `.tf` files are syntactically valid and internally consistent before you even run a plan.
   ```bash
   $ terraform validate
   Success! The configuration is valid.
   ```

2. **`terraform fmt` (Format)**: Automatically rewrites Terraform configuration files to a standard format and style. Keeps code clean and readable.

3. **`terraform default`**: Want to inspect the state?
   - `terraform state list`: Lists all resources in your state file.
   - `terraform show`: Shows human-readable output of your state or plan.
