# AWS CloudWatch Monitoring for EC2 (Free Tier Safe)

## 📌 Overview
Hands-on project to monitor EC2 CPU and memory usage using CloudWatch alarms, CloudWatch Agent, and SNS notifications — all within AWS Free Tier limits.

---

## 🔹 Free Tier Checklist
- EC2: t2.micro/t3.micro (750 hrs/month)
- S3: 5 GB storage, 20k GET, 2k PUT
- CloudWatch: 10 custom metrics, 5 alarms, 5 GB logs
- Billing alarm to monitor charges

---

## 🔹 Steps

### 1. Launch EC2 Instance
- Type: t2.micro
- OS: Amazon Linux 2023

### 2. Install CloudWatch Agent
```bash
sudo yum install amazon-cloudwatch-agent -y
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

### 3. Create Alarms
CPUUtilization (default metric)

MemoryUtilization (custom via agent)

Threshold: >80% CPU, >75% Memory

Action: SNS email alert

### 4. Create Billing Alarm
Enable billing alerts in Billing → Preferences

CloudWatch → Alarms → EstimatedCharges

Threshold: > ₹80 or $1

Action: SNS email alert

###🔹 Architecture Diagram
markdown
                ┌────────────┐
                │  EC2 (t2.micro) │
                └──────┬─────┘
                       ▼
         ┌────────────────────────┐
         │ CloudWatch Agent (Memory) │
         └──────┬─────┬────────────┘
                ▼     ▼
     ┌────────────┐ ┌────────────┐
     │ CPU Metric │ │ Memory Metric │
     └────┬────────┘ └────┬────────┘
          ▼               ▼
     ┌────────────────────────┐
     │ CloudWatch Alarms (CPU, Mem) │
     └────────────┬─────────────┘
                  ▼
         ┌────────────────┐
         │ SNS Topic (Email) │
         └────────────────┘
### 📸 Screenshots
EC2 instance launch

CloudWatch Agent config wizard

CloudWatch → Metrics (CPU + Memory)

CloudWatch → Alarms list

Billing alarm setup

###  Email notification

✅ Skills Demonstrated
EC2 performance monitoring

CloudWatch Agent setup

Alarm creation and SNS integration

Billing alarm for cost control

Free Tier optimization
