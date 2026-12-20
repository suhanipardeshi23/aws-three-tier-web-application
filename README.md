# aws-three-tier-web-application
AWS Three-Tier Web Application using EC2, ALB, Auto Scaling, Nginx, PHP-FPM, and Amazon RDS MySQL.
# AWS Three-Tier Web Application Architecture

## 🚀 Project Overview

This project demonstrates the design and implementation of a **Three-Tier Web Application Architecture on Amazon Web Services (AWS)**.

The primary objective is to understand how different application layers communicate with each other and how AWS services can be used to build a scalable, secure, and reliable web application infrastructure.

The application allows users to submit information through an HTML form. The PHP application processes the submitted data and stores it in an Amazon RDS MySQL database.

## 🏗️ Architecture Overview

The project follows a three-tier architecture:

### 1. Web Tier
- Nginx web server.
- Hosts the HTML form (`form.html`).
- Receives incoming HTTP requests through the Application Load Balancer.

### 2. Application Tier
- PHP application (`submit.php`).
- PHP-FPM for processing PHP requests.
- Processes form submissions.
- Communicates with the MySQL database.

### 3. Database Tier
- Amazon RDS for MySQL.
- Stores application data.
- Database access is restricted through network security configurations.

## 🖥️ Architecture Diagram

Add your AWS architecture diagram to the `architecture` folder and update the image path below.

![AWS Three-Tier Architecture](architecture/architecture-diagram.png)

### Application Flow

1. User accesses the web application through the Application Load Balancer.
2. The request is forwarded to the web tier.
3. Nginx serves the HTML form.
4. User submits the form.
5. PHP processes the submitted information.
6. The application connects to Amazon RDS MySQL.
7. Submitted data is stored in the database.

## 🛠️ Technologies and AWS Services

| Technology / Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Public Subnets | Host publicly accessible resources as configured |
| Private Subnets | Host private application/database resources as configured |
| Amazon EC2 | Compute infrastructure |
| Application Load Balancer | Distributes incoming traffic |
| Auto Scaling Group | Manages EC2 instance capacity |
| Nginx | Web server |
| PHP-FPM | PHP application processing |
| Amazon RDS | Managed MySQL database |
| Security Groups | Instance-level network access control |
| Network ACLs | Subnet-level network access control |
| Linux | Server administration |

## 📂 Project Structure

```text
aws-three-tier-web-application/
│
├── README.md
│
├── architecture/
│   └── architecture-diagram.png
│
├── web-tier/
│   ├── form.html
│   └── nginx/
│       └── nginx.conf
│
├── application-tier/
│   ├── submit.php
│   └── config.example.php
│
├── database/
│   └── schema.sql
│
├── screenshots/
│
└── .gitignore
```

## ⚙️ AWS Infrastructure Setup

### Step 1: Create Amazon VPC
- Create a custom VPC.
- Configure public and private subnets.
- Configure Internet Gateway and route tables.
- Configure network connectivity according to the architecture.

### Step 2: Configure EC2 Instances
- Launch EC2 instances using Amazon Linux or Ubuntu.
- Install and configure Nginx.
- Install PHP and PHP-FPM.
- Deploy the HTML and PHP application files.

### Step 3: Configure Application Load Balancer
- Create an Application Load Balancer.
- Configure listeners and target groups.
- Register the appropriate EC2 targets.
- Verify application accessibility through the load balancer.

### Step 4: Configure Auto Scaling Group
- Create a launch template.
- Configure an Auto Scaling Group.
- Attach the target group to the Auto Scaling Group.
- Configure desired, minimum, and maximum capacity.

### Step 5: Configure Amazon RDS
- Create an Amazon RDS MySQL database.
- Configure database connectivity.
- Configure database security.
- Connect the PHP application to the RDS endpoint.

### Step 6: Deploy the Application
- Deploy `form.html` on the web tier.
- Configure Nginx and PHP-FPM.
- Deploy `submit.php`.
- Configure database connection settings.
- Test form submission and database storage.

## 🔐 Security Configuration

The project explores AWS networking and security concepts, including:

- VPC isolation.
- Public and private subnet configuration.
- Security Group inbound and outbound rules.
- Network ACL configuration.
- Restricted database access.
- Private database connectivity.
- Separation of application and database layers.

**Security best practice:** Database credentials should be stored securely and must never be committed to GitHub.

## 📸 Project Screenshots

Add screenshots of your actual AWS implementation here.

Suggested screenshots:

1. VPC and subnet configuration.
2. EC2 instances.
3. Application Load Balancer.
4. Target Group health status.
5. Auto Scaling Group configuration.
6. Amazon RDS MySQL instance.
7. Web application interface.
8. Successful form submission.
9. Database records.

## 🎯 Key Learnings

Through this hands-on project, I gained practical experience in:

- Designing a three-tier cloud architecture.
- Creating and configuring Amazon VPC.
- Understanding public and private subnets.
- Deploying applications on EC2 instances.
- Configuring Nginx and PHP-FPM.
- Integrating PHP applications with MySQL.
- Configuring Application Load Balancers.
- Understanding Auto Scaling Groups.
- Managing AWS networking and security.
- Understanding communication between application layers.

## 🚀 Future Improvements

Some potential enhancements for this project include:

- Implement HTTPS using AWS Certificate Manager.
- Configure Route 53 for domain management.
- Use AWS Secrets Manager for database credentials.
- Implement infrastructure automation using Terraform.
- Configure CI/CD using GitHub Actions.
- Enable CloudWatch monitoring and alarms.
- Improve application security and availability.

## 👨‍💻 About Me

I am continuously learning and developing my practical skills in:

- Amazon Web Services (AWS)
- Linux Administration
- Cloud Computing
- DevOps
- Networking
- Infrastructure Automation

This project is part of my hands-on learning journey in cloud computing and AWS infrastructure.

## 🔗 Connect With Me

GitHub: https://github.com/suhanipardeshi23

LinkedIn: www.linkedin.com/in/suhani-pardeshi-a39424338

---

⭐ If you find this project useful, feel free to explore the repository!

**#AWS #CloudComputing #AmazonWebServices #DevOps #Linux #CloudArchitecture**

