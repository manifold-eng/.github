# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 2.x.x   | :white_check_mark: |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security seriously at MindFrame. If you discover a security vulnerability, please report it responsibly.

### How to Report

1. **DO NOT** create a public GitHub issue
2. Email **security@mindframe.com** with:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact assessment
   - Any suggested fixes (optional)

### What to Expect

| Timeline | Action |
|----------|--------|
| 24 hours | Acknowledgment of your report |
| 72 hours | Initial assessment and status update |
| 7-30 days | Resolution (depending on severity) |

### Severity Levels

| Severity | Examples | Target Resolution |
|----------|----------|-------------------|
| **Critical** | Remote code execution, authentication bypass, data breach | 24-48 hours |
| **High** | Privilege escalation, stored XSS, SQL injection | 1 week |
| **Medium** | Information disclosure, CSRF | 2 weeks |
| **Low** | Minor issues, best practice violations | Next release |

## Security Measures

### Data Protection

- All data encrypted at rest using AES-256
- All data encrypted in transit using TLS 1.3
- User API keys stored with symmetric encryption
- Database credentials managed via AWS Secrets Manager

### Authentication

- JWT-based authentication with short-lived access tokens
- Refresh token rotation on use
- Password hashing with bcrypt (cost factor 12)
- Rate limiting on authentication endpoints

### Infrastructure

- VPC isolation with private subnets
- WAF protection on public endpoints
- Regular security patching
- Automated vulnerability scanning

### Code Security

- Automated dependency scanning (Dependabot)
- Static analysis (CodeQL)
- Secret scanning enabled
- Required code review for all changes

## Responsible Disclosure

We kindly ask that you:

- Give us reasonable time to fix issues before public disclosure
- Avoid accessing or modifying other users' data
- Act in good faith to avoid privacy violations

## Recognition

We appreciate security researchers who help keep MindFrame secure. With your permission, we will:

- Credit you in our security acknowledgments
- Consider you for our bug bounty program (coming soon)

## Contact

- Security issues: security@mindframe.com
- General inquiries: support@mindframe.com

---

*Last updated: December 2024*
