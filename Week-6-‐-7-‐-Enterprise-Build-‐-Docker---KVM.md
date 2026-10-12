# TO DO LIST
This is one giant terraform project that will stand up a small company on the server in a single terraform apply command

## BEFORE YOU START
- Confirm with partner who is Student A / B (likely you = B: ports 4000-4012, corp_octet 51)
- Destroy old week 4/5 stuff to free RAM and disk
- Check images exist: ls -lh /opt/images/ /opt/images/orig/
- Get Part II files from instructor (main.tf, cloud-init-server.yaml, docker-compose.yml.tftpl)

## PART I - DOCKER APPS
- mkdir ~/enterprise-build, create main.tf, terraform.tfvars, .gitignore
- Build main.tf: providers, variables, locals, docker networks, docker containers
- Add services to tfvars:
>- Gitea 4000 (devops)
>- Draw.io 4001 (devops)
>- Vaultwarden 4002 (internal) - needs ADMIN_TOKEN + I_REALLY_WANT_VOLATILE_STORAGE=true
>- StirlingPDF 4003 (internal)
>- PrivateBin 4004 (internal)
>- MySQL 4006 (web)
>- WordPress 4007 (web) - WORDPRESS_DB_HOST = "mmehl-mysql"
>- 2 apps of your choice from selfh.st 4008+
- terraform apply
- Open each app in browser at http://192.168.3.220:<port>
- Run network isolation test (devops container -> MySQL should be blocked)

## PART I - VMS
- Add KVM sections to main.tf (corp network, cloud-init, volumes, windows disk copy, domains, outputs)
- Create cloud-init-server.yaml (password hash from: openssl passwd -6)
- Add vms to tfvars: mmehl-win-srv, mmehl-win11, mmehl-ubuntu-srv
- Run apply inside tmux (windows copies are slow)
- Verify: virsh list --all, virsh domifaddr, ping between VMs (IPs should be 192.168.51.x)
- View each VM in Cockpit Graphical console (these use VNC so it works in browser)

## PART II - DOCKER IN UBUNTU + NEXTTERM
- Drop in instructor's updated files, run terraform init again
- Add docker_apps to tfvars with nexterm under "mmehl-ubuntu-srv"
- terraform apply
- Tunnel to NextTerm: ssh -L 13000:<ubuntu-ip>:3000 cncs-sysadmin@192.168.3.220
- Open http://localhost:13000
- In NextTerm: SSH session to a Windows VM, RDP session to Windows 11

## WRAP-UP
- Add/remove demo: comment out one service in tfvars, apply (not destroy), show it's gone
- README.md with redacted tfvars example + screenshots
- Push main.tf, cloud-init-server.yaml, .gitignore, README.md, Part II files (NOT tfvars or state)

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

## PDF COPY FIXES

```
" > 3.0"           ->  "~> 3.0"
"qemu: /system"    ->  "qemu:///system"
k > v              ->  k => v
& and |            ->  && and || in shell commands
-all -format -rm   ->  --all --format --rm --remove-orphans
```


# Docker Networks
3 bridge networks created with student_name prefix

<img width="458" height="89" alt="image" src="https://github.com/user-attachments/assets/f0082e45-3c33-45a1-9d10-282ec46bd12c" />


# Docker Containers
8 containers running (6 required + 2 self-hosted) with correct images, ports in assigned range, and student_name prefix

<img width="844" height="183" alt="image" src="https://github.com/user-attachments/assets/190f63b5-9c90-4b7a-93b7-9f02d2f790c3" />


# Container Functionality Screenshots
Screenshots prove each required container is up AND functional (not just docker ps)

<img width="607" height="553" alt="image" src="https://github.com/user-attachments/assets/9c967e7c-9a2a-42f3-b193-b228be2de5f2" />

<img width="415" height="342" alt="image" src="https://github.com/user-attachments/assets/4b8b90bb-4a99-4d15-8165-8c14c4c6bd7f" />

<img width="346" height="273" alt="image" src="https://github.com/user-attachments/assets/8b1db89c-af42-41e7-9eb7-fefe57d4aace" />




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