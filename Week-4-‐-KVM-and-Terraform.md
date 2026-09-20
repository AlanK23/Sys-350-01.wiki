# TO DO LIST

**Setup**

- Verify KVM + libvirtd, make /opt/images, download win2k25.qcow2 and win11.qcow2

**Windows Server (windows-server/)**

- Write main.tf, variables.tf, outputs.tf, terraform.tfvars
- terraform init → plan → apply
- Verify with virsh list --all, connect via Spice or RDP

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

## Terraform Provider and Configuration
**main.tf** contains terraform block with dmacvicar/libvirt provider (version ~> 0.9) and provider block with uri = qemu:///system


## Variables and Student Isolation
variables.tf defines student_name with regex validation, cpu_cores, ram_size, image_path, and vm_name with correct types and defaults


## Disk Copy with terraform_data
terraform_data resource copies qcow2 image from /opt/images/ into libvirt storage pool; destroy provisioner removes copied image


## Domain (VM) Configuration
libvirt_domain resource defines VM with correct name, memory, vcpu, cpu passthrough, OS type, disk attachment, network interface, Spice graphics, and serial console


## Outputs and terraform.tfvars
<a href='http://outputs.tf'>outputs.tf</a> defines vm_name and vnc_display outputs; terraform.tfvars sets student_name and other personal defaults


## Deployment and Verification
terraform init/plan/apply succeeds; VM boots and is accessible via Spice or RDP; terraform destroy cleans up all resources


## GitHub Push
sys350-infra/ repository pushed to GitHub with .gitignore excluding .terraform/ and terraform.tfstate; per-VM directories (windows-server, windows-client) are properly structured