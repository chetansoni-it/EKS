---
theme: default
paginate: true
---

# 📂 Terraform Files & Folders
**Understanding the Anatomy of a Terraform Project**

---

## 📄 Main Configuration Files (`.tf`)

These files contain the actual instructions for what infrastructure you want to build. They are written in HCL (HashiCorp Configuration Language).

* **`main.tf`**: The primary entry point. Usually contains the core resource definitions (e.g., EC2 instances, VPCs).
* **`variables.tf`**: Used to define variables (inputs) that make your code dynamic.
* **`outputs.tf`**: Defines what information Terraform should print out after execution (e.g., getting the public IP of a new server).
* **`providers.tf`**: Used to configure the plugins (like AWS, Azure) and specify their versions.

---

## 🛠️ Configuration Example

**`main.tf`**
```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "MyWebServer"
  }
}
```

---

## 🎛️ Variable Definition vs Values

* **Definition (`variables.tf`)**: Tells Terraform that a variable exists and what type it is.
* **Values (`terraform.tfvars`)**: The actual data injected into the variables. Terraform automatically loads any file named `terraform.tfvars` or `*.auto.tfvars`.

**Example `terraform.tfvars`**:
```hcl
ami_id        = "ami-0c55b159cbfafe1f0"
instance_type = "t3.micro"
```

---

## 🧠 The Brain: State Files (`.tfstate`)

How does Terraform know what it has already created? The **State** file!

* **`terraform.tfstate`**: A JSON file that maps your `.tf` configuration to real-world cloud resources. **Never edit this file manually!**
* **`terraform.tfstate.backup`**: A local backup of the previous state, automatically created before the state is updated.

*Note: In enterprise environments, state files are usually stored remotely (like an AWS S3 bucket) rather than locally, to allow team collaboration and secure handling of sensitive data.*

---

## 📁 The Hidden Engine: `.terraform/` Directory

When you initialize a Terraform project, it downloads necessary plugins.

* **`.terraform/ folder`**: Contains the downloaded provider binaries (like the AWS plugin) and module source code. *You should add this folder to your `.gitignore`.*
* **`.terraform.lock.hcl`**: The Dependency Lock File. It locks the exact versions and checksums of the providers you are using, ensuring everyone on your team uses the exact same plugins.

---

## 🏗️ Typical Project Structure

A clean, standard Terraform project looks like this:

```text
my-project/
├── .terraform/                 # (Auto-generated) Provider plugins
├── .terraform.lock.hcl         # (Auto-generated) Version locks
├── main.tf                     # Core resources
├── variables.tf                # Variable declarations
├── outputs.tf                  # Information to output at the end
├── providers.tf                # Provider configuration
├── terraform.tfvars            # Sensitive/Environment specific values
└── terraform.tfstate           # (Auto-generated) The current state
```

### 📊 Visualizing the Relationships

```mermaid
graph TD
    subgraph Configuration
        main["main.tf"]
        vars["variables.tf"]
        outputs["outputs.tf"]
        providers["providers.tf"]
    end
    
    tfvars["terraform.tfvars"] -.->|Injects Values| vars
    vars -->|Used By| main
    main -->|Produces| outputs
    
    subgraph Engine & State
        state[("terraform.tfstate")]
        plugins["/.terraform/"]
    end
    
    main -.->|Tracked By| state
    providers -->|Downloads| plugins
```
