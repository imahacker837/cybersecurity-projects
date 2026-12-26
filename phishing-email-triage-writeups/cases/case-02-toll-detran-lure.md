# CASE-02: Brazilian Toll / DETRAN Phishing Lure

- **Date (UTC):** 2026-04-18
- **Verdict:** True Positive
- **Severity:** Medium
- **Analyst Notes:** Honeypot/training sample (`phishing@pot` recipient); already routed to Junk by Exchange Online Protection (SCL 9). Personal email found inside the decoded HTML was removed before publishing.

## 1. Metadata & Auth Checks
- **Display From / Envelope Sender:** `Debitos Pedagio Digital <pedagiodigital@pedagiodigital602920>` / `pedagiodigital@pedagiodigital602920`
- **Reply-To:** `Not present`
- **SPF / DKIM / DMARC:** `none` / `none` / `none`
- **Subject:** `Débito de pedágio detectado - evite juros e multa - ID: 244982703`

## 2. Artifacts & IOCs (Defanged)
- **Sender / Relay IP:** `140[.]82[.]48[.]92` (claimed local host `[127.0.1.1]`)
- **URLs:** `hxxps://www[.]google[.]com[.]br-pdg876058627@pdgpdpgd-992701035923[.]southamerica-east1[.]run[.]app`
- **Domains:** `pdgpdpgd-992701035923[.]southamerica-east1[.]run[.]app`, `pedagiodigital602920` (missing normal domain ending)
- **Attachment SHA-256:** `N/A`

## 3. Investigation Steps
1. Checked the authentication headers and saw `none` for SPF, DKIM, and DMARC, plus a sender domain (`pedagiodigital602920`) that doesn't resolve like a real website.
2. Checked the routing details: flagged the `140[.]82[.]48[.]92` relay IP and confirmed the mail filter already gave it a high spam score (`SCL: 9`, `JunkEmail`).
3. Base64-decoded both parts of the email: the plain-text part was just an HTML error fallback, and the HTML part pushed a fake toll fine (`R$ 195,23`) and license-point scare using an `@` link trick to hide a `run[.]app` destination.

## 4. Containment & Recommendations
- Confirm the message stayed out of inboxes (already in Junk).
- Block the `run[.]app` domain and sender pattern at the email gateway/proxy, and search logs to see if anyone else received it.
- Add or verify a filter rule for external emails with no SPF/DKIM/DMARC checks or `@` tricks inside links.
