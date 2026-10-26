# floci Installation (Lesson 2)
docker-compose.yml (or docker run) starts the floci/floci image with ports 4566 and 7001 mapped and the Docker socket mounted

# Terraform Provider Configuration (Lesson 3)
<a href='http://main.tf/</a> contains the terraform block with the hashicorp/aws provider (~> 5.0) and a provider block pointing all endpoints at localhost:4566

# S3 Static Website (Lesson 4)
Bucket with versioning and website hosting; site/index.html and site/error.html on disk and uploaded with aws_s3_object

# DynamoDB, Lambda, and IAM (Lesson 5)
CourseItems table, zipped lambda_function.py, aws_lambda_function items-api, and the IAM trust role it assumes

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