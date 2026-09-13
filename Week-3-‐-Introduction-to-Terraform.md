# TO DO LIST i think
---

## Build the Docker version of Nginx in Terraform

- Make a folder, create main.tf
- Copy in the Docker provider block, the student_name variable, host_port variable, and the four resources (image, network, volume, container) + the output block
- Put YOUR student name and an agreed-upon port in terraform.tfvars
- Run: terraform init → terraform plan → terraform apply → check docker ps → terraform destroy (then apply again to prove it rebuilds)

## Build the libvirt version of your VM in Terraform

- New file main-libvirt.tf in its own folder
- Copy in the libvirt provider block, student_name/vm_memory/vm_vcpu variables, and the network/pool/volume/domain resources + outputs
- Run: terraform init → terraform plan → terraform apply → check virsh list --all → terraform destroy (then apply again)

## Coordinate with your server partner

- Agree on ports before you apply (they gave a scheme: student A gets 8080/2222, student B gets 8081/2223, etc.) so you don't collide.

## Clean up your code and back it up

- Run terraform fmt and terraform validate
- Create a .gitignore (so state files and .tfvars never get committed)
- git init, commit your .tf files, push to VM #3

---

# Terraform Docker Code <br>
Completed Terraform configuration that defines a full Docker stack using the student_name variable for resource isolation. All resources use the ${var.student_name}- prefix. The stack is applied and the container is verified running.

## main.tf

```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "host_port" {
  description = "Port on the host (coordinate with your partner)"
  type        = number
  default     = 8080
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_network" "lan" {
  name = "${var.student_name}-sys350-lan"
}

resource "docker_volume" "web_data" {
  name = "${var.student_name}-nginx-html"
}

resource "docker_container" "web_server" {
  name  = "${var.student_name}-web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = var.host_port
  }

  networks_advanced {
    name = docker_network.lan.name
  }

  volumes {
    volume_name    = docker_volume.web_data.name
    container_path = "/usr/share/nginx/html"
    read_only      = false
  }
}

output "container_ip" {
  value = docker_container.web_server.network_data[0].ip_address
}
```

---

# Terraform libvirt Code <br>
Completed Terraform configuration that defines a full libvirt stack using the student_name variable for resource isolation. All resources use the ${var.student_name}- prefix. The stack is applied and the VM is verified running.

---

# Git Version Control <br>
Git repository initialized in the Terraform project directory. All .tf files and .gitignore committed with descriptive messages. Code pushed to a remote repository (VM #3 or GitHub). State file and .terraform/ directory excluded via .gitignore.

---

