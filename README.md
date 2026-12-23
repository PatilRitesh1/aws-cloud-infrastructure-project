# AWS Cloud Infrastructure & Web Application Deployment

## Project Overview

A hands-on cloud infrastructure project demonstrating the provisioning, configuration, deployment, monitoring and troubleshooting of a web application on Amazon Web Services (AWS).

The project uses a custom Virtual Private Cloud (VPC), an Ubuntu EC2 instance, EBS storage and an Nginx web server to host a personal portfolio website.

## Project Objectives

- Build custom AWS networking infrastructure.
- Provision and configure a Linux-based cloud server.
- Configure network access using security groups.
- Deploy a website using Nginx.
- Monitor infrastructure performance using CloudWatch.
- Perform basic Linux administration and troubleshooting.

## Architecture

![AWS Cloud Infrastructure Architecture](./aws-architecture.png.png)
The architecture demonstrates a single-instance AWS deployment using a custom VPC, public subnet, Internet Gateway, route table, security group, EC2, EBS, Nginx and CloudWatch monitoring.

## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Virtual cloud server |
| Amazon VPC | Custom network infrastructure |
| Amazon EBS | Persistent block storage |
| Internet Gateway | Internet connectivity |
| Route Tables | Network traffic routing |
| Security Groups | Instance-level network access control |
| Ubuntu Linux | Server operating system |
| Nginx | Web server |
| SSH | Remote server administration |
| SCP | Secure file transfer |
| Amazon CloudWatch | Infrastructure monitoring |
| HTML and CSS | Portfolio website |
| GitHub | Source code and documentation |

## Infrastructure Configuration

| Resource | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| Availability Zone | ap-south-1a |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet CIDR | 10.0.1.0/24 |
| Instance Type | t3.micro |
| Operating System | Ubuntu Linux |
| Storage | 8 GiB gp3 EBS |
| Web Server | Nginx |
| HTTP Port | 80 |
| SSH Port | 22 |

## Implementation Steps

1. Created a custom VPC.
2. Created a public subnet and enabled public IPv4 assignment.
3. Created and attached an Internet Gateway.
4. Configured a public route table.
5. Associated the route table with the public subnet.
6. Configured security group rules for HTTP and SSH.
7. Provisioned an Ubuntu EC2 instance with EBS storage.
8. Established remote connectivity using SSH.
9. Installed and configured Nginx.
10. Deployed a custom portfolio website.
11. Monitored CPU and network metrics using CloudWatch.
12. Verified server health and analysed application logs.
13. Backed up website source code using SCP.

## Nginx Installation

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

## Website Deployment

The portfolio website was deployed in the Nginx document root:

```text
/var/www/html/index.html
```

## Monitoring and Troubleshooting

The following commands were used to inspect server health, resource utilization and application logs.

```bash
free -h
df -h
uptime
sudo systemctl status nginx
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
curl -I http://localhost
```

## Deployment Verification

- Nginx service: Active and running
- HTTP response: 200 OK
- Website accessibility: Successfully verified
- CloudWatch CPU and network metrics: Verified
- Linux memory and disk usage: Inspected
- Nginx access and error logs: Analysed

## Security Considerations

- Configured security groups to control inbound traffic.
- Used SSH key-based authentication for remote access.
- Used SCP for secure file transfer.
- Private keys and AWS credentials are excluded from the repository.
- SSH access should be restricted to trusted IP addresses.

## Key Learning Outcomes

- AWS infrastructure provisioning
- VPC networking and CIDR addressing
- Public subnet configuration
- Network routing and access control
- Linux server administration
- Web application deployment
- Infrastructure monitoring
- Application log analysis
- Basic cloud troubleshooting
- Technical documentation

## Future Enhancements

- Automate infrastructure provisioning using Terraform.
- Implement CI/CD using GitHub Actions.
- Containerize the application using Docker.
- Configure HTTPS using TLS certificates.
- Implement load balancing and auto scaling.
- Configure automated monitoring alerts.

## Project Scope

This is a hands-on learning project using a single EC2 instance. It is not a production-grade or highly available deployment. The AWS resources may be stopped or terminated to avoid unnecessary costs.

## Author

**Ritesh Patil**

MCA Student | Aspiring Cloud & DevOps Engineer

GitHub: https://github.com/PatilRitesh1
## Project Screenshots

### 1. Custom VPC Configuration
![VPC Configuration](./screenshots/01-vpc.png)

### 2. Public Route Table Configuration
![Route Table](./screenshots/02-route-table.png)

### 3. Amazon EC2 Instance
![EC2 Instance](./screenshots/03-ec2.png)

### 4. Deployed Portfolio Website
![Portfolio Website](./screenshots/04-website.png)

### 5. Amazon CloudWatch Monitoring
![CloudWatch Monitoring](./screenshots/05-cloudwatch.png)

### 6. Linux Administration and Troubleshooting
![Linux Administration](./screenshots/06-linux.png)
