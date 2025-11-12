Terraform + AWS + MySQL + Python Integration
Overview

This project automates the creation of an EC2 instance inside an existing VPC and Security Group, runs a Docker container with MySQL, and then uses Python to create a database, table, and insert data.

🧱 Architecture

Terraform provisions:

An EC2 instance inside the existing VPC.

Security Group allowing SSH (22) and MySQL (3306).

Installs Docker and runs a MySQL container.

Python (sri.py):

Connects to the MySQL container.

Creates a database and a table.

Inserts and displays sample employee data.

⚙️ Prerequisites

AWS account with IAM user (Access Key + Secret Key)

Visual Studio Code (VS Code)

Terraform installed

Python 3 installed (on local machine)

AWS Key Pair (.pem file)

Internet access

🪜 Steps to Execute
STEP 1 — Configure AWS Credentials in VS Code

Login using your IAM credentials:

aws configure


Enter:

AWS Access Key ID

AWS Secret Access Key

Default region: ap-south-1

STEP 2 — Setup Project Folder

Create a new directory and move into it:

mkdir terraform-mysql
cd terraform-mysql

STEP 3 — Create the Terraform & Python Files
Files to include:
main.tf
security.tf
variables.tf
terraform.tfvars
output.tf
sri.py

STEP 4 — Terraform Configuration
main.tf
provider "aws" {
  region = var.region
}

data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

resource "aws_instance" "mysql_instance" {
  ami                         = var.ami
  instance_type               = var.instance_type
  subnet_id                   = data.aws_subnets.default.ids[0]
  key_name                    = var.key_name
  vpc_security_group_ids      = [aws_security_group.mysql_sg.id]
  associate_public_ip_address = true

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install docker python3 -y
              systemctl start docker
              systemctl enable docker
              usermod -aG docker ec2-user
              docker run -d --name mysql -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 mysql:latest
              EOF

  tags = {
    Name = "Terraform-MySQL"
  }
}

security.tf
resource "aws_security_group" "mysql_sg" {
  name        = "allow_ssh_mysql"
  description = "Allow SSH and MySQL"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "SSH access"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "MySQL access"
    from_port   = 3306
    to_port     = 3306
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "allow_ssh_mysql"
  }
}

variables.tf
variable "region" {
  default = "ap-south-1"
}

variable "instance_type" {
  default = "t3.micro"
}

variable "ami" {
  default = "ami-071edcf66e251a763" # Amazon Linux 2
}

variable "key_name" {
  description = "AWS Key Pair Name"
  type        = string
}

terraform.tfvars
region        = "ap-south-1"
instance_type = "t3.micro"
key_name      = "eeeeeee"

output.tf
output "instance_public_ip" {
  value = aws_instance.mysql_instance.public_ip
}

output "vpc_id" {
  value = data.aws_vpc.default.id
}

output "subnet_id" {
  value = data.aws_subnets.default.ids[0]
}

output "security_group_id" {
  value = aws_security_group.mysql_sg.id
}

STEP 5 — Run Terraform Commands
terraform init
terraform validate
terraform plan
terraform apply -auto-approve


When complete, Terraform will display the EC2 public IP.

STEP 6 — Connect to EC2

SSH into your instance:

ssh -i "C:\Users\sivam\.ssh\eeeeeee.pem" ec2-user@<instance_public_ip>


Check Docker & MySQL:

docker ps
docker exec -it <container_id> bash
mysql -u root -p
# password: root
show databases;


If no databases exist, proceed to run your Python script.

STEP 7 — Run Python Script
Install the required package
python -m pip install mysql-connector-python

sri.py
# (Full script as given in your setup)

Run it:
python sri.py

STEP 8 — Verify Database

Back inside the MySQL container:

mysql -u root -p
# password: root

show databases;
use company;
select * from employees;


✅ You should now see all inserted employees.

🧾 Outputs

EC2 Public IP

VPC ID

Subnet ID

Security Group ID
