# Terraform: CloudWatch Monitoring & SNS Alerting

A Terraform module that provisions **AWS CloudWatch alarms** wired to **SNS notification topics** — enabling real-time infrastructure monitoring and automated alerting for production workloads.

---

## What This Does

Monitors AWS infrastructure metrics and sends alerts to subscribed endpoints (email, SMS, Lambda, etc.) when thresholds are breached — a foundational pattern for any production-grade observability setup.

---

## Infrastructure Components

```
├── main.tf                  # CloudWatch alarms and SNS topic configuration
├── output.tf                # Output values (SNS ARNs, alarm names)
├── provider.tf              # AWS provider configuration
└── .terraform.lock.hcl      # Provider dependency lock
```

---

## AWS Services Used

`CloudWatch` · `SNS (Simple Notification Service)` · `IAM`

---

## Key Concepts Demonstrated

- **Observability** — metric-based alarms on key infrastructure signals
- **Event-driven alerting** — SNS fan-out to multiple notification channels
- **Infrastructure as Code** — fully repeatable, version-controlled monitoring setup
- **Operational excellence** — proactive alerting before issues become incidents

---

## Typical Use Cases

- CPU utilisation alerts on EC2 instances
- RDS storage or connection threshold breaches
- Application Load Balancer error rate spikes
- Custom metric alarms for business KPIs

---

## Prerequisites

- Terraform >= 1.0
- AWS CLI configured with appropriate IAM permissions
- SNS subscription endpoint (email, SMS, or Lambda ARN)

---

## Usage

```bash
terraform init
terraform plan
terraform apply
```

---

## Author

**Leena Al-Khalili** — Digital Transformation Leader | AWS Solutions Architect  
[LinkedIn](https://www.linkedin.com/in/leena-alkhalili/) · [GitHub](https://github.com/LeenaKH123)

