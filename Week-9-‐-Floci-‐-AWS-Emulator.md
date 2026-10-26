# floci Installation (Lesson 2)
docker-compose.yml (or docker run) starts the floci/floci image with ports 4566 and 7001 mapped and the Docker socket mounted

<img width="846" height="49" alt="image" src="https://github.com/user-attachments/assets/d4d921ca-fa44-428d-9972-5bc4ce06ab22" />
<img width="841" height="338" alt="image" src="https://github.com/user-attachments/assets/742ea9be-0b1c-4158-9cc9-8aa6808b4b0f" />
<img width="846" height="31" alt="image" src="https://github.com/user-attachments/assets/96d769a9-c32e-4351-8510-e4633fc33148" />

# Terraform Provider Configuration (Lesson 3)
<a href='http://main.tf/</a> contains the terraform block with the hashicorp/aws provider (~> 5.0) and a provider block pointing all endpoints at localhost:4566

<img width="385" height="491" alt="image" src="https://github.com/user-attachments/assets/8fb42d38-22f5-4859-a673-2ef92dcee297" />
<img width="562" height="227" alt="image" src="https://github.com/user-attachments/assets/dbf33cc5-19a7-4ec6-a9ff-f350f29cadb2" />

# S3 Static Website (Lesson 4)
Bucket with versioning and website hosting; site/index.html and site/error.html on disk and uploaded with aws_s3_object

<img width="490" height="335" alt="image" src="https://github.com/user-attachments/assets/a8728a68-59df-4696-a06f-fb70b54f1cf0" />

- This is all 3 in 1 screenshot

# DynamoDB, Lambda, and IAM (Lesson 5)
CourseItems table, zipped lambda_function.py, aws_lambda_function items-api, and the IAM trust role it assumes

<img width="410" height="454" alt="image" src="https://github.com/user-attachments/assets/4971ebf5-639d-4024-a87b-9458b002b86c" />
<img width="478" height="140" alt="image" src="https://github.com/user-attachments/assets/bc42720f-069e-4259-9109-cb8791f75ef0" />

# EC2 Instances (Lesson 6)
<a href='http://data.aws/</a>_ami Amazon Linux 2023 lookup, web security group, t3.micro instance, key pair, and SSH login as root

# RDS Database (Lesson 7)
aws_db_instance postgres 16.3 that reaches available, outputs its endpoint, and answers a real psql query

# PHP + Apache with user_data (Lesson 8)
aws_instance php whose user_data installs httpd and PHP, writes index.php, starts the services, and serves the page

# Cumulative Configuration and Cleanup
Lessons 3-8 accumulate into one <a href='http://main.tf/</a>; terraform destroy removes everything

# Service Verification Screenshots
Screenshots of terminal output proving the floci services are running, captured from the student's own environment

# GitHub Submission
The finished lab is pushed to a GitHub repository and the student provides a direct link to that repository with the Terraform code