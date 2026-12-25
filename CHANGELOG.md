# Changelog

## 0.1.0 (2026-12-25)

- Initial release. Guides a Google Account security audit: Security Checkup, signed-in devices, linked and third-party app access, passkeys, 2-Step Verification, recovery information and recovery contacts, then a checklist report.
- A check that was not opened stays "not checked". The skill never asks for passwords or codes and never changes the account.
- Source credit: News from Google, "70 of our most helpful tips and prompts of 2026", items 65 and 70, https://x.com/NewsFromGoogle/status/2135763894199050439; Google Security Checkup post, https://blog.google/innovation-and-ai/technology/safety-security/google-security-checkup/; World Password Day 2026, https://blog.google/innovation-and-ai/technology/safety-security/world-password-day-2026/. Method restated in our own words.
- `scripts/audit_report_check.py`: checks required sections, allowed statuses, evidence, and leaked secrets.
