SCREENSHOTS
>- docker ps
>- docker network ls
>- Each app working in browser
>- Isolation test blocked
>- virsh list, VM IPs, ping test
>- Console of each of the 3 VMs
>- RDP into each Windows VM
>- NextTerm with active SSH and RDP sessions
>- Add/remove demo

# Docker Networks
3 bridge networks created with student_name prefix

<img width="458" height="89" alt="image" src="https://github.com/user-attachments/assets/f0082e45-3c33-45a1-9d10-282ec46bd12c" />


# Docker Containers
8 containers running (6 required + 2 self-hosted) with correct images, ports in assigned range, and student_name prefix

<img width="844" height="183" alt="image" src="https://github.com/user-attachments/assets/190f63b5-9c90-4b7a-93b7-9f02d2f790c3" />


# Container Functionality Screenshots
Screenshots prove each required container is up AND functional (not just docker ps)

<img width="400" height="350" alt="image" src="https://github.com/user-attachments/assets/9c967e7c-9a2a-42f3-b193-b228be2de5f2" />

<img width="415" height="342" alt="image" src="https://github.com/user-attachments/assets/4b8b90bb-4a99-4d15-8165-8c14c4c6bd7f" />

<img width="400" height="350" alt="image" src="https://github.com/user-attachments/assets/8b1db89c-af42-41e7-9eb7-fefe57d4aace" />

<img width="450" height="350" alt="image" src="https://github.com/user-attachments/assets/903f3fe1-4bf8-4618-824a-569b61abdbbc" />

<img width="450" height="350" alt="image" src="https://github.com/user-attachments/assets/cc135669-4173-4286-a6ac-fbe9f2363b61" />




# Network Isolation
Containers on different Docker networks cannot communicate

# Docker Terraform
<a href=[main.tf](http://main.tflinks/)</a> uses kreuzwerker/docker provider, for_each, student_name variable with validation

# Self-Hosted Apps
2 additional Docker services chosen from <a href= http://selfh.st/apps > selfh.st/apps</a>, added to terraform.tfvars

# KVM VMs
3 VMs (1 win-srv, 1 win11, 1 ubuntu-srv) running with correct OS, vCPU, RAM, and student_name prefix

# KVM Network
Single NAT LAN segment, all 3 VMs on same subnet, DHCP working, ping test passes

# KVM Terraform
<a href= http://main.tf > main.tf</a> uses dmacvicar/libvirt provider, win-server/win11/ubuntu-server profiles, disk copy + domain

# VM Access Screenshots
Screenshot evidence of successful access to EACH of the 3 VMs

# RDP Screenshots
RDP access screenshots for each Windows VM

# NextTerm + RDP/SSH
NextTerm running on Ubuntu VM, active SSH and RDP connections shown

# Git Repository
One project directory present, .gitignore correct, README includes redacted tfvars example, screenshots included

# Add/Remove Demo
Commented-out service/VM removed by terraform apply (not destroy)