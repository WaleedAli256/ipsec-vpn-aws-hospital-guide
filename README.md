# IPsec Site-to-Site VPN: AWS to Hospital Network

> Production-ready implementation guide for secure healthcare data transmission

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 Purpose

Step-by-step guide to establish an encrypted IPsec tunnel between **AWS VPC** (Elastic Beanstalk) and a **hospital's on-premise network** for secure transmission of patient data.

Compliant with: **NHS DSPT** | **HIPAA** | **GDPR** | **ISO 27001**

## 📚 What's Inside

- [Full Implementation Guide](./IMPLEMENTATION_GUIDE.md) - Complete step-by-step
- [Machine-readable spec](./ipsec_implementation.json) - JSON format
- AWS CLI commands for automation
- Hospital handover template
- Monitoring & runbook procedures

## 🚀 Quick Start

1. Collect hospital network info (see Phase 0)
2. Verify no CIDR overlap between networks
3. Follow Phase 1-5 sequentially
4. Test thoroughly before production

## 🔒 Security Highlights

- **IKEv2** with AES-256-GCM
- **SHA2-256/384** integrity
- **DH Group 14+** (no weak crypto)
- TLS 1.2+ layered on top
- PSK rotation every 90-180 days
- CloudWatch logging for audit

## 🏥 Healthcare Compliance

Covers requirements for:
- NHS Digital Security and Protection Toolkit (DSPT)
- HIPAA Security Rule 164.312(e)(1)
- UK GDPR Article 32
- ISO 27001:2013 controls

## 💡 Who This Is For

- DevOps engineers setting up AWS VPN
- Hospital IT/network administrators
- Healthcare Information Governance officers
- Security/compliance teams

## 📖 Documentation

See [IMPLEMENTATION_GUIDE.md](./IMPLEMENTATION_GUIDE.md) for the full guide.

## 🤝 Contributing

Found an error or have improvements? PRs welcome!

## ⚖️ License

MIT License - feel free to use and modify for your organization.

## ⚠️ Disclaimer

This guide is provided as-is for educational purposes. Always consult your security team and conduct proper risk assessments before implementing in production.

---

**Not affiliated with AWS or NHS. Community-maintained resource.**
