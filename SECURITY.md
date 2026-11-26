# Security policy

## Reporting a vulnerability

Please do **not** open a public issue. Email **info@mec-ad.ae** with the subject "Security report" and a short description. We reply within 3 working days.

## Rules for everyone who works on Majestic code

1. **No secrets in code.** API keys, passwords and tokens go in `.env.local` (git-ignored) or the hosting provider's secret settings, never in a committed file or README.
2. **No client data in repositories.** Contracts, owner details, drawings and correspondence stay on the company server.
3. **Private by default.** Every Majestic repository is private unless the owner decides otherwise.
4. **Review before production.** Nothing is deployed without the technical review of Bilal Boulaalam and company approval.
