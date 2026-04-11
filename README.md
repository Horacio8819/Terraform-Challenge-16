# AWS Scalable Web Application Infrastructure (Terraform)

This project provisions a scalable, production-ready AWS infrastructure using Terraform. It deploys a load-balanced, auto-scaled EC2 cluster running a Node.js application, with optional monitoring, autoscaling policies, and DNS configuration.

---

## 🚀 Features

- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Launch Template with user data bootstrap
- Public subnets across availability zones
- Environment-based configuration (dev, staging, production)
- CloudWatch alarms for CPU monitoring
- SNS alerts (email notifications)
- Scheduled autoscaling (business hours scaling)
- Optional Route53 DNS setup

---

## 🏗 Architecture Overview

Internet
│
▼
[ Application Load Balancer ]
│
▼
[ Target Group ]
│
▼
[ Auto Scaling Group ]
│
▼
[ EC2 Instances (Node.js App) ]


---

## ⚙️ Requirements

- Terraform >= 1.5
- AWS CLI configured
- An AWS account

---

## 📦 Providers

- AWS (`hashicorp/aws` ~> 6.0)

---

## 🔧 Configuration

### Required Variables

You must define the following variables:

| Variable | Description |
|--------|------------|
| `aws_region` | AWS region (e.g. `us-east-1`) |
| `environment` | `dev`, `staging`, or `production` |
| `cluster_name` | Name of the cluster |
| `project_name` | Project identifier |
| `team_name` | Owner/team |
| `key_name` | EC2 key pair |
| `public_subnets` | Map of AZ suffix → CIDR block |
| `server_template_version` | App version identifier |

### Optional Variables

| Variable | Description |
|--------|------------|
| `enable_autoscaling` | Enable scaling policies |
| `enable_detailed_monitoring` | Enable CloudWatch alarm |
| `alert_email` | Email for alerts |
| `create_dns_record` | Enable Route53 setup |
| `route53_zone_name` | Hosted zone name |
| `domain_name` | DNS record name |

---

## 🌍 Environment Behavior

The infrastructure automatically adapts based on the `environment` variable:

| Environment | Instance Type | Min Size | Max Size | Port |
|------------|--------------|----------|----------|------|
| dev        | t3.micro     | 2        | 4        | 3030 |
| staging    | t3.small     | 3        | 6        | 3040 |
| production | t3.small     | 4        | 10       | 3050 |

---

## 🔐 Security

- ALB allows inbound HTTP (port 80) from anywhere
- EC2 instances only accept traffic from ALB
- All outbound traffic is allowed

---

## 📈 Autoscaling

### Dynamic Scaling
- Scale out: +1 instance
- Scale in: -1 instance

### Scheduled Scaling
- Scale up at **09:00**
- Scale down at **17:00**

---

## 📊 Monitoring & Alerts

- CloudWatch alarm triggers when CPU > 80%
- Notifications sent via SNS
- Optional email subscription

---

## 🌐 DNS (Optional)

- Creates Route53 hosted zone
- Points domain to ALB via alias record

---

## 📁 Project Structure

.
├── main.tf
├── variables.tf
├── outputs.tf
├── user_data.sh.tpl
└── README.md


