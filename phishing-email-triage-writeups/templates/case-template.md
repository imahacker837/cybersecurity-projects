# CASE-XX: <Short Title>

- **Date (UTC):** YYYY-MM-DD
- **Verdict:** True Positive | Suspicious | False Positive
- **Severity:** Low | Medium | High
- **Analyst Notes:** Sanitized lab/training exercise (no PII, real tenant IDs, or live tracking tokens).

## 1. Metadata & Auth Checks
- **Display From / Envelope Sender:** `<redacted>` / `<redacted>`
- **Reply-To:** `<redacted>`
- **SPF / DKIM / DMARC:** `pass/fail` / `pass/fail` / `pass/fail`
- **Subject:** `<sanitized subject>`

## 2. Artifacts & IOCs (Defanged)
- **URLs:** `hxxps://example-login[.]invalid/auth`
- **Domains:** `example-login[.]invalid`
- **Attachment SHA-256:** `<sha256 or N/A>`

## 3. Investigation Steps
1. ...
2. ...

## 4. Containment & Recommendations
- ...
