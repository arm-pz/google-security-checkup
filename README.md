# google-security-checkup

An agent skill that walks someone through a Google Account security audit: run Google Security Checkup, review signed-in devices, review and remove unused third-party or linked app access, set up passkeys, confirm recovery information and recovery contacts, and check 2-Step Verification. It writes a checklist report from what the person confirms. A check they did not open stays "not checked". It never asks for a password, passkey or verification code, and it never signs in or changes settings itself.

```
npx skills add arm-pz/google-security-checkup
```

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The report checker needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `google-security-checkup` appears in your agent's skill list.

## Ask it things like

- "Audit my Google Account security."
- "Who can get into my Google Account? Check devices and third-party apps."
- "Help me switch my Google Account to passkeys."
- "Add a recovery contact and tell me what's still open."

## How it works

1. Starts at [Google Security Checkup](https://myaccount.google.com/security-checkup).
2. Reviews signed-in devices and sessions.
3. Reviews linked apps: Sign in with Google, apps with access to Google Account data, and account links the other way.
4. Checks passkeys, and recommends creating one only on a device the person owns.
5. Records whether 2-Step Verification is on.
6. Confirms recovery phone, recovery email, and recovery contacts.
7. Writes the report and runs `scripts/audit_report_check.py`.

```
python3 scripts/audit_report_check.py report.md
python3 -m unittest discover -s scripts
```

## What it does not do

- Sign in to Google, change settings, or remove access for the person.
- Ask for or store passwords, passkeys, backup codes or verification codes.
- Audit a website or app before launch: use `web-preflight` or `pre-ship-security-red-team`.
- Audit Google Ads or Google Analytics accounts.
- Manage security for a Google Workspace organization.
- Build passkey sign-in into an app.

## Credit

Based on News from Google's X Article [70 of our most helpful tips and prompts of 2026](https://x.com/NewsFromGoogle/status/2135763894199050439), items 65 ("Audit third-party Google Account access and switch to passkeys") and 70 (recovery contacts). The checkup steps come from Google's [Security Checkup post](https://blog.google/innovation-and-ai/technology/safety-security/google-security-checkup/). Passkeys, 2-Step Verification and recovery contacts also come from [World Password Day 2026](https://blog.google/innovation-and-ai/technology/safety-security/world-password-day-2026/) by Sriram Karra and Claire Forszt, and from the Google Account Help pages listed in [`references/official-steps.md`](references/official-steps.md). This skill restates that guidance in its own words. Unofficial; not affiliated with Google.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, inputs, procedure, report rules |
| `references/official-steps.md` | Verified Google links and the steps for each check |
| `references/report-template.md` | Report shape and status meanings |
| `references/source-notes.md` | Where each part of the method comes from |
| `references/trigger-cases.md` | Trigger cases, reviewed by hand |
| `scripts/audit_report_check.py` | Checks a finished report |
| `scripts/test_audit_report_check.py` | Tests for the report checker |
| `evals/evals.json` | Eval prompts for the skill |

## License

MIT-0. See `LICENSE`.
