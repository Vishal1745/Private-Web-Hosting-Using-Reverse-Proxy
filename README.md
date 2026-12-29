# 🚀 Private Web Hosting Using AWS VPC & Apache Reverse Proxy

## 📌 Project Overview

Designed and implemented a private web hosting architecture using AWS networking and compute services.

The website is hosted on a private EC2 instance and made accessible through a public EC2 instance configured as an Apache Reverse Proxy.

## 🏗️ AWS Architecture

### 1. Network Architecture

![AWS Architecture](architecture/architecture.png)

## ☁️ AWS Services & Technologies

- Amazon VPC
- Public and Private Subnets
- Amazon EC2
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Apache HTTP Server
- Apache Reverse Proxy
- Linux
- SSH

## ⚙️ Implementation

1. Created a custom VPC with public and private subnets.
2. Configured Internet Gateway, NAT Gateway, and route tables.
3. Launched separate public and private EC2 instances.
4. Installed Apache HTTP Server on the private EC2 instance.
5. Hosted the website on the private EC2 instance.
6. Configured Apache Reverse Proxy on the public EC2 instance.
7. Used `ProxyPass` and `ProxyPassReverse` to forward HTTP requests to the private web server.
8. Verified Apache service status and website connectivity.

## 🔄 How It Works

1. A user accesses the website using the public EC2 instance's public IP.
2. Apache Reverse Proxy receives the HTTP request.
3. The request is forwarded to the private EC2 instance.
4. Apache Web Server serves the website.
5. The response is returned through the reverse proxy.

## 📸 Project Screenshots

### VPC Connectivity
![VPC Connectivity](screenshots/vpc-connectivity.png)

### EC2 Instances
![EC2 Instances](screenshots/EC2-Instances.jpg)

### Apache Reverse Proxy Configuration
![Reverse Proxy](screenshots/reverse-proxy.png)

### Apache Service Status
![Apache Service Status](screenshots/apache-service-status.png)

## 💡 Key Learnings

- AWS VPC and subnet configuration.
- Public and private network architecture.
- Internet Gateway and NAT Gateway concepts.
- EC2 provisioning and Linux administration.
- Apache Web Server configuration.
- Reverse Proxy implementation.
- SSH connectivity and network troubleshooting.

## 🔮 Future Improvements

- Implement HTTPS using SSL/TLS.
- Configure an Application Load Balancer.
- Automate infrastructure using Terraform.

## 👨‍💻 Author

**Vishal Kasle**

Aspiring Cloud & DevOps Engineer

