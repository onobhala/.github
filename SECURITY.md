# Security Policy

Onobhala connects to your payment, analytics, and error-tracking accounts, so it handles API keys and business data. We take security reports seriously and appreciate responsible disclosure.

## Supported versions

Onobhala is in early development and has no stable release yet. Until 1.0, security fixes are applied to the latest release and the `main` branch only.

| Version        | Supported |
| -------------- | --------- |
| Latest release | Yes       |
| `main`         | Yes       |
| Older releases | No        |

## Reporting a vulnerability

**Please do not open a public issue, discussion, or pull request for security problems.**

Use one of these private channels:

1. **GitHub private vulnerability reporting (preferred).** Open the **Security** tab of the affected repository and choose **Report a vulnerability**.
2. **Email:** onobhala.app@gmail.com. Use this if you cannot use GitHub. Include "Onobhala security" in the subject line.

If you are unsure which repository is affected, report it on `app` and we will route it.

Please include:

- A description of the issue and its potential impact
- Steps to reproduce, or a proof of concept
- The affected repository, version, or commit
- Any suggested fix, if you have one

## What to expect

- **Acknowledgement** within 3 business days
- **Initial assessment** (confirmed, needs more information, or declined) within 7 days
- **Fix and disclosure plan** shared with you once confirmed. We aim to fix critical issues within 30 days and will tell you if more time is needed.
- **Credit** in the release notes and advisory, unless you prefer to stay anonymous

We will keep you updated and coordinate a disclosure date with you. We ask that you do not disclose the issue publicly until a fix is available or we have agreed on a date.

## Scope

We are especially interested in reports about:

- Exposure, leakage, or weak protection of stored credentials or API keys
- Secrets appearing in logs, error messages, or API responses
- Authentication or session weaknesses
- One integration being able to read another integration's credentials or data
- Injection, SSRF, or remote code execution
- Vulnerabilities in dependencies that are exploitable in Onobhala

Out of scope:

- Issues that require a compromised host or an already-leaked encryption key
- Misconfiguration of a self-hosted instance (for example, running without HTTPS or using a weak password)
- Social engineering, phishing, or physical attacks
- Denial of service through unrealistic volumes of traffic
- Vulnerabilities in third-party services we integrate with (report those to the provider)

## Good practice for users

- Use **read-only API keys** and the narrowest OAuth scopes available. Each integration documents its minimum permissions.
- Keep your encryption key outside the repository and back it up securely.
- Run Onobhala behind HTTPS and keep it updated.

## Safe harbor

If you act in good faith, avoid privacy violations and data destruction, and only test against your own instances, we will not pursue legal action over your research. We do not currently offer monetary bounties.
