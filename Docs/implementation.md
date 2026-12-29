# AWS Private Web Hosting Using VPC & Apache Reverse Proxy

## 1. Project Overview

This project demonstrates the implementation of private web hosting using Amazon Web Services (AWS), where a website is hosted on a private EC2 instance and accessed through a public EC2 instance configured as an Apache Reverse Proxy.

The main objective is to understand AWS networking, public and private subnet architecture, EC2 configuration, Linux server administration, and reverse proxy implementation.

The architecture provides a controlled entry point for incoming website requests while keeping the backend web server in a private subnet.

## 2. Project Objectives

- Design a custom AWS VPC network architecture.
- Understand public and private subnet configurations.
- Configure Internet Gateway and NAT Gateway.
- Deploy public and private EC2 instances.
- Host a website on a private EC2 instance.
- Configure Apache Reverse Proxy on a public EC2 instance.
- Establish communication between public and private EC2 instances.
- Test and verify end-to-end website accessibility.

## 3. AWS Services and Technologies

| Service / Technology | Purpose |
|---|---|
| Amazon VPC | Provides an isolated network environment. |
| Public Subnet | Hosts the internet-facing EC2 instance. |
| Private Subnet | Hosts the backend web server. |
| Internet Gateway | Enables internet connectivity for public subnet resources. |
| NAT Gateway | Provides outbound internet access to private subnet resources. |
| Route Tables | Control network traffic routing. |
| Amazon EC2 | Provides virtual servers for hosting and proxy services. |
| Apache HTTP Server | Hosts the website and handles HTTP requests. |
| Apache Reverse Proxy | Forwards incoming requests to the private web server. |
| Linux | Operating system and server administration environment. |
| SSH | Provides remote server access. |

## 4. Network Architecture

The infrastructure is deployed inside a custom Amazon VPC containing two subnets.

### 4.1 Public Subnet

The public subnet contains:

- Public EC2 instance.
- Apache HTTP Server configured as a Reverse Proxy.
- NAT Gateway.

The public subnet is associated with a public route table that routes internet-bound traffic through the Internet Gateway.

### 4.2 Private Subnet

The private subnet contains:

- Private EC2 instance.
- Apache Web Server.
- Hosted website.

The private subnet is associated with a private route table that uses the NAT Gateway for outbound internet connectivity.

The private EC2 instance does not require a public IP address to communicate with the public EC2 instance inside the VPC.

### 4.3 Internet Gateway

An Internet Gateway is attached to the VPC to provide internet connectivity to resources in the public subnet through the public route table.

### 4.4 NAT Gateway

The NAT Gateway allows resources in the private subnet to initiate outbound internet connections, such as downloading software packages and updates.

It does not allow unsolicited inbound internet connections to the private EC2 instance.

### 4.5 Route Table Configuration

**Public Route Table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | Internet Gateway |

**Private Route Table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | NAT Gateway |

## 5. EC2 Instance Configuration

Two EC2 instances are used in this project.

### Public EC2 Instance

Responsibilities:

- Acts as the public-facing entry point.
- Runs Apache HTTP Server.
- Configured as an Apache Reverse Proxy.
- Receives incoming HTTP requests.
- Forwards requests to the private EC2 instance.

### Private EC2 Instance

Responsibilities:

- Hosts the website.
- Runs Apache HTTP Server.
- Serves website content to the reverse proxy.
- Communicates with the public EC2 instance through its private IP address.

## 6. Apache Web Server Configuration

Apache HTTP Server is installed and configured on the private EC2 instance.

The website files are placed inside the Apache document root:

bash
/var/www/html/


The Apache service is started and enabled to run automatically during system startup.

The web server responds to HTTP requests received from the public EC2 reverse proxy.

## 7. Apache Reverse Proxy Configuration

Apache HTTP Server is configured on the public EC2 instance to act as a Reverse Proxy.

The required Apache proxy modules include:

- mod_proxy
- mod_proxy_http

### Configuration File

Example configuration:

apache
<VirtualHost *:80>

    ProxyPreserveHost On

    ProxyPass / http://10.0.28.49:80/
    ProxyPassReverse / http://10.0.28.49:80/

</VirtualHost>

### Configuration Explanation

**ProxyPreserveHost On**

Preserves the original HTTP Host header when forwarding requests.

**ProxyPass**

Forwards incoming requests from the public server to the private web server.

**ProxyPassReverse**

Adjusts certain redirect response headers returned by the backend server.

## 8. How the Architecture Works

The website request follows this process:

1. A user enters the public EC2 instance's public IP address in a web browser.
2. The Internet Gateway provides the network path to the public EC2 instance.
3. Apache Reverse Proxy receives the incoming HTTP request.
4. The reverse proxy forwards the request to the private EC2 instance using its private IP address.
5. Apache Web Server on the private EC2 instance processes the request and serves the website.
6. The response is returned to the public EC2 instance.
7. The reverse proxy forwards the response to the user's browser.

## 9. Security Considerations

The following security practices are important for this architecture:

- Keep the backend web server in a private subnet.
- Restrict inbound HTTP access to the private EC2 instance to the public EC2 instance's security group.
- Allow SSH access only from trusted sources.
- Avoid exposing private server details and credentials publicly.
- Use HTTPS with SSL/TLS for production environments.
- Review Security Group and Network ACL configurations.

## 10. Testing and Verification

The following checks help verify the implementation:

| Component | Verification |
|---|---|
| VPC | Verify VPC and subnet configuration. |
| Internet Gateway | Verify attachment to the VPC. |
| NAT Gateway | Verify availability and subnet placement. |
| Route Tables | Verify public and private routes. |
| Public EC2 | Verify Apache service status. |
| Private EC2 | Verify Apache web server status. |
| Reverse Proxy | Verify Apache configuration syntax. |
| Website | Access the website using the public EC2 IP address. |

Useful Linux commands:

**Check Apache service:**

bash
sudo systemctl status httpd


**Check Apache configuration:**

bash
sudo httpd -t


**Check proxy modules:**

bash
sudo httpd -M | grep proxy
```

**Test backend connectivity from the public EC2 instance:**

bash
curl -I http://PRIVATE_EC2_IP/


**Test website accessibility:**

text
http://PUBLIC_EC2_IP


Note: Commands shown above use the Amazon Linux/RHEL Apache service conventions. Ubuntu commonly uses `apache2` instead of `httpd`.

## 11. Challenges and Learning Outcomes

During this project, I gained practical experience in:

- Designing AWS VPC networking architecture.
- Understanding public and private subnet communication.
- Configuring Internet Gateway and NAT Gateway.
- Provisioning and managing EC2 instances.
- Installing and configuring Apache HTTP Server.
- Implementing Apache Reverse Proxy.
- Understanding HTTP request and response forwarding.
- Establishing communication between AWS resources.
- Troubleshooting network connectivity and server configurations.

## 12. Future Enhancements

The project can be improved by implementing:

- HTTPS using SSL/TLS certificates.
- Application Load Balancer for improved traffic management.
- Infrastructure automation using Terraform.
- Monitoring using Amazon CloudWatch.
- Centralized logging and automated deployment.

## 13. Conclusion

This project provided hands-on experience in designing and implementing a private web hosting architecture using AWS networking and compute services.

By combining Amazon VPC, EC2, Internet Gateway, NAT Gateway, and Apache Reverse Proxy, I learned how to connect public-facing infrastructure with a privately hosted web application.

The project strengthened my practical understanding of cloud networking, Linux administration, web server configuration, and reverse proxy architecture.

---

**Author:** Vishal Kasle

**Project:** Private Web Hosting Using AWS VPC & Apache Reverse Proxy

**Domain:** Cloud Computing & DevOps