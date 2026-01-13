# Capaius AI Gateway (AWS Terraform Module)

<p align="center">
  <img src="https://avatars.githubusercontent.com/u/254653727" alt="Capaius Logo" width="200"/>
</p>

<p align="center">
  <b>The VPC-Resident Gateway for Enterprise AI Governance.</b><br>
  Stop LLM "Bill Shock" and Enforce Data Sovereignty with Near-Zero Latency.
</p>

<p align="center">
  <a href="https://capaius.com"><strong>Website</strong></a> · 
  <a href="https://capaius.com/#waitlist"><strong>Join Private Beta</strong></a> · 
  <a href="mailto:dev@capaius.com"><strong>Technical Inquiries</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"/>
  <img src="https://img.shields.io/badge/Status-Private_Beta-emerald.svg" alt="Status"/>
  <img src="https://img.shields.io/badge/Provider-AWS-orange.svg" alt="AWS"/>
  <img src="https://img.shields.io/badge/IaC-Terraform-623CE4.svg" alt="Terraform"/>
</p>

---

## 🛑 The Problem: The $50,000 Recursive Loop

Native cloud billing alerts (like AWS Budgets) often have a **24-hour delay**. In the era of high-throughput LLMs, that is long enough for a single recursive loop or an unoptimized sandbox to burn an entire annual budget before you receive an email.

**Capaius** is the missing "Circuit Breaker" for your AI infrastructure.

## 🛡️ The Solution: VPC-Resident Governance

Capaius is a lightweight, high-performance gateway deployed **inside your own VPC**. It intercepts LLM API calls in real-time to enforce hard-budget caps and ensure sensitive data never leaves your secure perimeter.

### Key Features
- 🔒 **Data Sovereignty:** Prompts and PII stay within your AWS account. No third-party SaaS processing.
- ⚡ **Near-Zero Latency:** Built for high-performance inference with minimal overhead.
- 🛑 **Hard-Budget Caps:** Instant request termination the moment a budget is reached.
- 🏢 **Multi-Model Governance:** Unified control for AWS Bedrock, OpenAI, and Azure AI.
- 🤖 **Anomaly Detection:** Automatically identifies and halts runaway recursive LLM calls.

---

## 🚀 Quick Start (Example Usage)

Capaius is designed to be "Infrastructure as Code" first. You can deploy the gateway and set global governance policies in minutes using Terraform.

```hcl
module "capaius_gateway" {
  source  = "github.com/capaius/terraform-aws-capaius"
  version = "0.1.0"

  vpc_id     = "vpc-0a1b2c3d4e5f6g7h8"
  subnet_ids = ["subnet-111", "subnet-222"]

  # Enforce hard-budget caps
  daily_budget_usd = 50.00
  alerts_at        = [0.5, 0.8, 1.0] # 50%, 80%, and 100% of budget

  # Define allowed models
  allowed_models = [
    "bedrock/anthropic.claude-3-sonnet",
    "openai/gpt-4o"
  ]

  # Enable PrivateLink for secure provider communication
  enable_privatelink = true

  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

## ⚙️ Architecture

The Capaius Gateway operates as a stateless, high-performance proxy within your VPC boundary. 

1. **Request Interception:** Your application sends an LLM request to the internal Capaius endpoint (instead of calling Bedrock/OpenAI directly).
2. **Real-time Quota Check:** The gateway performs a sub-10ms check against your defined budget using a local low-latency cache.
3. **Secure Forwarding:** If authorized, the request is forwarded to the AI provider via **AWS PrivateLink** (for Bedrock) or a secure egress for OpenAI.
4. **Token Enforcement:** The response is parsed for token counts, the local budget is updated, and the result is returned to the application.
5. **Instant Circuit Breaking:** If a request exceeds the quota or a recursive loop is detected, Capaius severs the connection and returns a `429 Budget Exceeded` response.

---

## 📄 Project Status: Private Beta

We are currently performing a **Technical Pulse Check** and running a Private Beta for enterprise partners. 

### Roadmap:
- [x] AWS Bedrock Integration Core
- [x] Terraform Provider Specification
- [ ] OpenAI/Azure Proxy Support (In progress)
- [ ] Automated PII Redaction Layer (Planned)

### Want Early Access?
We are looking for 10-15 DevOps teams to test our initial modules. Sign up at [Capaius.com](https://capaius.com) to receive:
1. The **Reference Architecture PDF**.
2. An invite to our private Terraform Registry.
3. Direct access to our engineering team.

---

## 🤝 Security & Privacy

Capaius is built on a **Zero-Knowledge Architecture**. 
* **You host the gateway**, we do not.
* **Your prompts never leave your VPC.**
* Your API keys are managed by your own **AWS Secrets Manager**.

---

## ⚖️ License

Copyright © 2026 Capaius.  
Distributed under the **Apache License, Version 2.0**. See `LICENSE` for more information.

---

<p align="center">
  Built for the modern, secure, and cost-conscious infrastructure stack.<br>
  <b>Cap the Bill · ai Infrastructure · usage at Scale.</b>
</p>