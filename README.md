# Vartech Security

> **AWS Cloud Security Solutions**
> Eliminate privilege blind spots. Detect what traditional tools miss.

---

## About Us

Vartech Security specializes in AWS cloud security solutions that detect privilege escalation threats traditional PAM solutions and AWS-native tools miss.

Based in Australia, we serve global AWS customers who need comprehensive privileged access visibility without the complexity and cost of traditional enterprise PAM solutions.

### Our Mission

**Eliminate security blind spots** between cloud IAM policies and server-level privilege configurations.

Traditional security tools create a dangerous gap:
- **AWS Access Analyzer** sees IAM policies but can't scan inside EC2 instances
- **PAM solutions** manage server access but miss cloud-level permissions
- **The blind spot** between them is where breaches happen

We close that gap.

---

## Products

### AWS Shadow Access Scanner

**Unified IAM + Server Backdoor Detection**

The first AWS security tool to comprehensively scan BOTH IAM policies AND server-level privilege configurations in a single automated workflow.

**What It Detects:**
- ✅ IAM wildcard policies and overprivileged roles
- ✅ SSH authorized_keys backdoors (all users, including service accounts)
- ✅ Sudo NOPASSWD configurations and dangerous commands
- ✅ Shadow accounts (UID=0 duplicates, password sharing, empty passwords)

**Key Features:**
- **Automated Daily Scans:** EventBridge scheduling (daily, weekly, or custom time)
- **Smart Suppression:** Multi-select bulk operations eliminate alert fatigue
- **Zero-Agent Deployment:** Agentless scanning via AWS Systems Manager
- **Complete Privacy:** Runs 100% in your AWS account, you own all data
- **Predictable Pricing:** $9/server/month flat rate

**Available on AWS Marketplace** *(coming soon)*

[Learn More](https://github.com/arain11/vartechsecurity/wiki) | [Documentation](https://github.com/arain11/vartechsecurity/wiki/Getting-Started)

---

## Why Vartech Security?

### For AWS Security Teams (10-200 Servers)

**The Problem:**
You're running AWS Access Analyzer for IAM policies. You might have a PAM solution for server access. But between them lies a critical blind spot:
- SSH keys on 47 production servers (Access Analyzer can't see these)
- Sudo configurations granting silent root access (PAM doesn't scan these)
- Shadow UID=0 accounts bypassing all monitoring (neither tool detects)

**Our Solution:**
Unified scanning across IAM + server privilege configurations. One tool, complete visibility, no blind spots.

### For Compliance Officers

**Audit-Ready Privilege Inventory:**
- Complete privileged access documentation (IAM + servers)
- Exportable reports (JSON + Markdown + HTML)
- Suppression audit trail for accepted risks
- Automated continuous monitoring for compliance maintenance

### For DevSecOps Teams

**Set-and-Forget Security Monitoring:**
- Automated daily scans with email notifications
- Smart suppression workflow (handle 100+ findings in minutes)
- Zero operational overhead (no agents to maintain)
- Clear remediation guidance for every finding

---

## Technology

**Built for AWS:**
- CloudFormation deployment (one-click, 2 minutes)
- AWS Lambda + Systems Manager (serverless, agentless)
- S3 storage (your bucket, your data)
- EventBridge scheduling (automated monitoring)

**Security-First Design:**
- Read-only permissions (no modification access)
- Runs entirely in customer AWS account
- Zero data sharing with vendor
- Open security model (you control everything)

**Enterprise-Grade Quality:**
- 100% test coverage
- Automated E2E testing (Playwright)
- CloudFormation validated
- Production-ready v2.2.0

---

## Company Information

**Legal Entity:** Vartech Pty Ltd
**Location:** Australia
**Industry:** Cloud Security, AWS Solutions
**Founded:** 2025

**Contact:**
- **Email:** security@vartechsecurity.com
- **Support:** support@vartechsecurity.com
- **AWS Marketplace:** *(coming soon)*

---

## AWS Marketplace

**Product Listing:** *In Review - UNLISTED Test Listing*
**Pricing:** $9/server/month (Contract pricing, flat-rate)
**Availability:** All AWS commercial regions
**Support:** Email support with 24-48 hour response time

---

## Resources

- [Product Documentation](https://github.com/arain11/vartechsecurity/wiki)
- [Getting Started Guide](https://github.com/arain11/vartechsecurity/wiki/Getting-Started)
- [AWS Marketplace Listing](https://aws.amazon.com/marketplace) *(coming soon)*
- [Support & Contact](mailto:support@vartechsecurity.com)

---

## License

**Business Source License 1.1**
Licensed for use exclusively under AWS Marketplace subscription.

Copyright © 2025 Vartech Pty Ltd. All Rights Reserved.

---

**Built with AWS. Secured by Vartech.**
