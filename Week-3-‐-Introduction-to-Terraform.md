# TO DO LIST i think
---
## Clean up Module 1 stuff
- Run the Docker cleanup commands, then the libvirt/VM cleanup commands, then the verification commands — so your server is a blank slate.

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

---

# Terraform libvirt Code <br>
Completed Terraform configuration that defines a full libvirt stack using the student_name variable for resource isolation. All resources use the ${var.student_name}- prefix. The stack is applied and the VM is verified running.

---

# Git Version Control <br>
Git repository initialized in the Terraform project directory. All .tf files and .gitignore committed with descriptive messages. Code pushed to a remote repository (VM #3 or GitHub). State file and .terraform/ directory excluded via .gitignore.

---

