# CASE-03: HIDDEN Singapore Promotional Email (MailerLite)

- **Date (UTC):** 2026-11-27
- **Verdict:** False Positive
- **Severity:** Low
- **Analyst Notes:** Legitimate bulk marketing email sent via MailerLite; headers only were provided (no decoded body/URLs). Recipient address redacted before publishing.

## 1. Metadata & Auth Checks
- **Display From / Envelope Sender:** `HIDDEN Singapore <hi@hiddenxp.com>` / `mlsend[.]com` (relay `mail042.mlsend.com`, `185[.]225[.]161[.]42`)
- **Reply-To:** `HIDDEN Singapore <cat@hiddenxp.com>`
- **SPF / DKIM / DMARC:** `pass` / `pass` (`hiddenxp.com`, `mlsend.com`) / `pass`
- **Subject:** `Bank error in your favour: 20% off all experiences`

## 2. Artifacts & IOCs (Defanged)
- **Sender / Relay IP:** `185[.]225[.]161[.]42` (`mail042[.]mlsend[.]com`)
- **URLs:** `N/A` (header-only export; unsubscribe header references `oaqay[.]clicks[.]mlsend[.]com`)
- **Domains:** `hiddenxp[.]com`, `mlsend[.]com`
- **Attachment SHA-256:** `N/A`

## 3. Investigation Steps
1. Verified `Authentication-Results` and `Received-SPF`: SPF, DKIM (both `hiddenxp.com` and `mlsend.com`), and DMARC all passed with composite auth pass.
2. Reviewed bulk-mail indicators (`Precedence: bulk`, `Feedback-ID: ...:MailerLite`, `List-Unsubscribe-Post`) and EOP delivery signals (`SCL: 1`, `SFV:NSPM`, `DIR:INB`).
3. Evaluated the subject line (*"Bank error in your favour..."*) as playful promotional copy rather than an urgent account-compromise or invoice lure; checked `Reply-To` (`cat@hiddenxp.com`) for alignment with the sender domain.

## 4. Containment & Recommendations
- No blocking or containment required; archive, unsubscribe via trusted account settings if unwanted, or delete.
- If a future campaign using `mlsend.com` shows auth failures or redirects to credential-harvesting domains, re-triage as a compromise/lookalike campaign.
