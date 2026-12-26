# Phishing Email Triage Write-Ups

Sanitized SOC phishing investigations focusing on header authentication analysis, URL/attachment inspection, verdict rationale, and containment steps.

## Triage Workflow
1. **Scope & Headers:** Verify `From`, `Reply-To`, `Return-Path`, `Received` hops, and `SPF`/`DKIM`/`DMARC` alignment.
2. **Payload & Links:** Defang URLs (`hxxp`), inspect redirects/landing pages safely, and hash attachments without executing them.
3. **Context & Blast Radius:** Check mailbox rules, OAuth consents, and whether other users received matching lures.
4. **Verdict & Containment:** Classify (`True Positive - Malicious`, `True Positive - Graymail/BEC`, `False Positive`), purge/block IOCs, and document lessons learned.

## Cases
| ID | Scenario | Verdict | Key Signals |
| :--- | :--- | :--- | :--- |
| [CASE-01](./cases/case-01-email-spotify-promo.md) | Spotify Premium promo check | False Positive | SPF pass (`em[.]spotify[.]com`), `wl[.]spotify[.]com` tracking URL, SCL `-1` |
| [CASE-02](cases/case-02-toll-detran-lure.md) | Toll / DETRAN fine lure (`@`-URL confusion) | True Positive | SPF/DKIM/DMARC `none`, malformed sender domain, `run[.]app` lure |
| [CASE-03](cases/case-03-placeholder.md) | *Pending sample* (e.g., BEC / malicious attachment) | *TBD* | Add one sanitized `.eml` or BTLO/Malware-Traffic-Analysis sample |
