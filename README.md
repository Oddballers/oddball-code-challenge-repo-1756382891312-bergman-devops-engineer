# oddball-code-challenge-repo-1756382891312-bergman-devops-engineer

# Coding Challenge

## Problem Description
Welcome, Josh! We are excited to have you participate in our coding challenge for the DevOps Engineer position at Oddball. In this challenge, you will simulate a simple CI/CD pipeline using GitHub Actions, Terraform, and Ansible. This will give you the opportunity to demonstrate your skills in automating deploys, managing infrastructure, and writing automation scripts.

You will be provided with starter code files containing Terraform and Ansible configurations that are intentionally flawed. Your task will be to debug the scripts, implement a CI/CD pipeline, and ensure the infrastructure can be deployed successfully to AWS.

## Requirements
1. **Debug the provided Terraform and Ansible scripts**: Identify and fix the bugs in the provided starter files.
2. **Create a GitHub Actions workflow**: Automate the deployment of the infrastructure using GitHub Actions. The workflow should trigger on pushes to the main branch.
3. **Document your code**: Provide clear comments in your code to explain your thought process and decisions.
4. **Deploy the infrastructure**: Ensure that the infrastructure can be deployed successfully to AWS. You will need AWS credentials for this step.
5. **Include a README**: Write a README file that explains how to run your CI/CD pipeline, including any prerequisites.

## Technical Specifications
- **Terraform**: Use Terraform to define and provision the infrastructure.
- **Ansible**: Use Ansible to configure the deployed resources.
- **GitHub Actions**: Create a CI/CD pipeline using GitHub Actions.
- **AWS**: You will be deploying your resources to AWS. You can use services like EC2, S3, or RDS as necessary.

## Evaluation Criteria
Your submission will be evaluated based on the following criteria:
- **Functionality**: Does the CI/CD pipeline successfully deploy the infrastructure?
- **Code Quality**: Is your code well-organized, readable, and properly commented?
- **Debugging**: Were you able to identify and resolve the bugs in the starter files?
- **Documentation**: Is the README clear and informative, allowing others to replicate your process?

## Submission Instructions
1. Fork the repository containing this challenge.
2. Implement your solution in your forked repository.
3. Once completed, create a pull request to the original repository.
4. Include a brief summary of the changes you made and any challenges you faced.

## Starter Code Files
1. **`main.tf`**: This file contains the Terraform configuration to set up an S3 bucket and an EC2 instance. It has some errors that need to be fixed.
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-name"
  acl    = "private"

  tags = {
    Name        = "MyBucket"
    Environment = "Dev"
  }
}

resource "aws_instance" "my_instance" {
  ami           = "ami-0c55b159cbfafe1f0" // This may need to be changed
  instance_type = "t2.micro"
  
  tags = {
    Name = "MyInstance"
  }
}
```

2. **`playbook.yml`**: This Ansible playbook is intended to install and configure a web server on the EC2 instance. It contains a few syntax errors.
```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: Install Apache
      yum:
        name: httpd
        state: present
    
    - name: Start Apache
      service:
        name: httpd
        state: started
        enabled: yes
      when: ansible_distribution == "CentOS"
```

3. **`ci-cd.yml`**: This is a template for your GitHub Actions workflow. It has some placeholders that you need to fill in.
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Terraform
        run: |
          curl -o terraform.zip https://releases.hashicorp.com/terraform/1.0.0/terraform_1.0.0_linux_amd64.zip
          unzip terraform.zip
          sudo mv terraform /usr/local/bin/

      - name: Initialize Terraform
        run: terraform init

      - name: Apply Terraform
        run: terraform apply -auto-approve

      - name: Run Ansible Playbook
        run: ansible-playbook playbook.yml
```

Good luck, Josh! We can’t wait to see what you will build!