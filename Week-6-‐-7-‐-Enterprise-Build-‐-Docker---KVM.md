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

<img width="457" height="359" alt="image" src="https://github.com/user-attachments/assets/c44f5c4b-9375-4089-b132-e4e4c24c6e3a" />

<img width="395" height="280" alt="image" src="https://github.com/user-attachments/assets/810de008-38b3-4144-9df1-8340f0ac213c" />

<img width="306" height="253" alt="image" src="https://github.com/user-attachments/assets/23a7549d-158b-45b5-90c4-cc91251b1978" />


# Network Isolation
Containers on different Docker networks cannot communicate

<img width="851" height="119" alt="image" src="https://github.com/user-attachments/assets/024003fe-6874-4bb5-8da9-f3cf583ba2a2" />


# Docker Terraform
<a href=[main.tf](http://main.tflinks/)</a> uses kreuzwerker/docker provider, for_each, student_name variable with validation

<img width="304" height="233" alt="image" src="https://github.com/user-attachments/assets/45eb9132-c2c3-424d-a0a1-9745e69f78d9" />
<img width="500" height="324" alt="image" src="https://github.com/user-attachments/assets/49f9861d-b737-45f0-b3df-50b4c3741b3e" />
<img width="664" height="379" alt="image" src="https://github.com/user-attachments/assets/c30f24d3-1ad0-4baf-9f66-c9d64855c8d8" />


# Self-Hosted Apps
2 additional Docker services chosen from <a href= http://selfh.st/apps > selfh.st/apps</a>, added to terraform.tfvars

<img width="413" height="140" alt="image" src="https://github.com/user-attachments/assets/ba32c4bd-2296-41ae-9633-f0a0202b2d31" />


# KVM VMs
3 VMs (1 win-srv, 1 win11, 1 ubuntu-srv) running with correct OS, vCPU, RAM, and student_name prefix

<img width="312" height="326" alt="image" src="https://github.com/user-attachments/assets/5f1bee0f-e536-449b-9650-fcdee0ecd1bd" />


# KVM Network
Single NAT LAN segment, all 3 VMs on same subnet, DHCP working, ping test passes

<img width="586" height="41" alt="image" src="https://github.com/user-attachments/assets/bbc99674-067a-4be4-8ced-188c140fc86a" />
<img width="846" height="90" alt="image" src="https://github.com/user-attachments/assets/3ce9c148-33dd-471e-9515-567142efd236" />
<img width="404" height="299" alt="image" src="https://github.com/user-attachments/assets/477ae784-da6d-4f2a-9b83-054ec7f3ff56" />


# KVM Terraform
<a href= http://main.tf > main.tf</a> uses dmacvicar/libvirt provider, win-server/win11/ubuntu-server profiles, disk copy + domain

<img width="345" height="184" alt="image" src="https://github.com/user-attachments/assets/32983b62-370c-4955-bddd-0b4414236a8c" />
<img width="659" height="242" alt="image" src="https://github.com/user-attachments/assets/1032a9bb-eeaf-4ff0-a0d9-c45441bae5fa" />
<img width="514" height="190" alt="image" src="https://github.com/user-attachments/assets/d087fb70-d5f1-4dfd-a15a-1e4cc4caaa61" />


# VM Access Screenshots
Screenshot evidence of successful access to EACH of the 3 VMs

<img width="152" height="69" alt="image" src="https://github.com/user-attachments/assets/470ebb65-16d5-4d22-a0d2-272e3740809f" />
<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/ffe032ff-1867-44cc-97b1-552d660bddf3" />
<img width="362" height="250" alt="image" src="https://github.com/user-attachments/assets/7aa36635-6e7b-4d90-83cc-03fda4fe92c5" />


# RDP Screenshots
RDP access screenshots for each Windows VM

# NextTerm + RDP/SSH
NextTerm running on Ubuntu VM, active SSH and RDP connections shown

# Git Repository
One project directory present, .gitignore correct, README includes redacted tfvars example, screenshots included

https://github.com/AlanK23/Sec-350-01/tree/main/week67/mmehl-enterprise 
