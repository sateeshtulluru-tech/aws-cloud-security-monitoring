# aws-cloud-security-monitoring
aws-cloud-security-monitoring/
├── README.md              ← Project overview, architecture diagram
├── terraform/
│   ├── main.tf            ← VPC, EC2, S3, RDS, IAM
│   ├── variables.tf
│   └── outputs.tf
├── lambda/
│   └── auto_remediation.py  ← S3 block public access, SG rules
├── config-rules/
│   └── cis_benchmark_rules.json
└── screenshots/           ← GuardDuty findings, Security Hub dashboard
