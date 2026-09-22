# TO DO LIST


**Windows 11 (windows-client/)**

- Same four files, pointed at win11.qcow2, vm_name = "client1"
- Apply and confirm both VMs run at once

**Teardown**

- terraform destroy one directory, confirm the other survives
- Copied qcow2 gone from /var/lib/libvirt/images/, original still in /opt/images/

**Git**

- .gitignore for .terraform/ and terraform.tfstate*
- Init, commit, push sys350-infra to GitHub, confirm no state files

**Screenshots**

- Apply output, virsh list --all, Windows desktop, destroy + empty list, GitHub tree

---

# Terraform Provider and Configuration
**main.tf** contains terraform block with dmacvicar/libvirt provider (version ~> 0.9) and provider block with uri = qemu:///system

<img width="516" height="281" alt="{A5F16309-1219-4C91-84A9-03255425FEE9}" src="https://github.com/user-attachments/assets/523736a8-d1ca-4091-ba31-512624edaedb" />


# Variables and Student Isolation
variables.tf defines student_name with regex validation, cpu_cores, ram_size, image_path, and vm_name with correct types and defaults

<img width="625" height="639" alt="image" src="https://github.com/user-attachments/assets/476056b0-d3ba-4468-8aec-782eca3169d9" />


# Disk Copy with terraform_data
terraform_data resource copies qcow2 image from /opt/images/ into libvirt storage pool; destroy provisioner removes copied image

<img width="968" height="298" alt="image" src="https://github.com/user-attachments/assets/f659bc1f-896d-48ed-b0dd-9787bcb34dab" />


# Domain (VM) Configuration
libvirt_domain resource defines VM with correct name, memory, vcpu, cpu passthrough, OS type, disk attachment, network interface, Spice graphics, and serial console

<img width="811" height="797" alt="image" src="https://github.com/user-attachments/assets/1bf844f3-5d1f-402c-b259-57051a96fd2a" />

<img width="611" height="841" alt="image" src="https://github.com/user-attachments/assets/440091f1-cd38-4c79-8111-21e27121160f" />


# Outputs and terraform.tfvars
href link for outputs.tf defines vm_name and vnc_display outputs; terraform.tfvars sets student_name and other personal defaults

<img width="589" height="136" alt="image" src="https://github.com/user-attachments/assets/41abe6b4-2979-485d-9c24-88884fa02ba9" />

<img width="560" height="125" alt="image" src="https://github.com/user-attachments/assets/c78bbb63-c9c7-432d-8344-228c89298017" />

# Deployment and Verification
terraform init/plan/apply succeeds; VM boots and is accessible via Spice or RDP; terraform destroy cleans up all resources

<img width="860" height="232" alt="image" src="https://github.com/user-attachments/assets/07a799e0-e75f-43ce-98dd-002a5b0583d8" />

<img width="528" height="139" alt="image" src="https://github.com/user-attachments/assets/30e79f57-6d7e-4d8f-ad6e-eace93642067" />

- idk what dc1 is in comparison to alank-dc1

# GitHub Push
sys350-infra/ repository pushed to GitHub with .gitignore excluding .terraform/ and terraform.tfstate; per-VM directories (windows-server, windows-client) are properly structured