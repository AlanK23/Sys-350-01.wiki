# Docker Compose LAMP Stack
docker-compose.yml with MySQL, PHP/Apache, volumes, networking, and working curl test

<img width="844" height="103" alt="image" src="https://github.com/user-attachments/assets/12e7cc30-84c1-44db-81f9-f937ebd703a9" />

<img width="1095" height="181" alt="image" src="https://github.com/user-attachments/assets/954be122-b964-4c54-a26e-16f6bfe39b33" />


# Teraform Provider and Resources
**main.tf** with kreuzwerker/docker provider, docker_network, docker_volume, docker_image, docker_container resources

<img width="503" height="397" alt="image" src="https://github.com/user-attachments/assets/a726a7ef-785e-46af-9f9b-ee4c3121fcb2" />

<img width="494" height="403" alt="image" src="https://github.com/user-attachments/assets/23049c9c-5b27-4406-bf92-1592f666574e" />

<img width="434" height="429" alt="image" src="https://github.com/user-attachments/assets/820c6d56-24a1-41fb-bb88-48b0b720de16" />


# Variables and Student Isolation
**variables.tf** with student_name validation, web_port, mysql credentials; terraform.tfvars with personal settings

<img width="507" height="401" alt="image" src="https://github.com/user-attachments/assets/53fa6bc5-11a2-4e6e-a703-8e06532f555f" />


# Scaling with count
web container uses count parameter; web_count variable controls container count; ports scale with count.index

<img width="1093" height="457" alt="image" src="https://github.com/user-attachments/assets/fda5a0b5-6a82-418d-ba25-da70f8147d3e" />


# Deployment and Verification
terraform init/plan/apply succeeds; all containers running; curl returns success; terraform destroy cleans up

<img width="1097" height="344" alt="image" src="https://github.com/user-attachments/assets/654111a2-d023-4ed1-ad32-e85765f98290" />

<img width="859" height="440" alt="image" src="https://github.com/user-attachments/assets/1d0bc276-ef56-42fe-b0eb-9a0472eaea33" />

<img width="655" height="58" alt="{E3122641-38B8-46BC-8EED-748AB373BE32}" src="https://github.com/user-attachments/assets/9fe4ca51-ed91-4a5d-93a8-5c7ee444d7ee" />

# GitHub Push
lamp-stack-terraform/ pushed to GitHub with .gitignore excluding .terraform/ and terraform.tfvars

- done

---

# POST LAB CHANGES

I reenabled apparmor with: sudo status enable apparmor