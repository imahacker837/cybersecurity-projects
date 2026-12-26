# CASE-01: Spotify Premium Promo Check

- **Date (UTC):** 2026-12-25
- **Verdict:** False Positive
- **Severity:** Low
- **Analyst Notes:** Triage of a legitimate marketing email using screenshot review, raw header inspection, and link check; external images were blocked by default. DKIM and DMARC headers were not present in the exported source.

## 1. Metadata & Auth Checks
- **Display From / Envelope Sender:** `Spotify <no-reply@spotify.com>` / `em[.]spotify[.]com` (relay `o47.ptr4125.spotify.com`, `159[.]183[.]114[.]182`)
- **Reply-To:** `Not present`
- **SPF / DKIM / DMARC:** `pass` / `not in header` / `not in header`
- **Subject:** `Last chance on your offer`

## 2. Artifacts & IOCs (Defanged)
- **URLs:** `hxxps://wl[.]spotify[.]com/ss/c/u001[.]95D4tRKjX4tGR0wKR8c-VzVBpqqgiHil023zeBbCD0e1Mu_Fqivro2MTWtOJ5R3EM9zob2O9T-dFkUfwnPMBimpiSLQa3UgWXCXZpEVscLLOCw2yM0UWpJDgr_7PDArO/4wv/Yqs4__dcRQmMsMFa3yWBQQ/h1/h001[.]ifRywf0AgS2sDnIARlc2Woqbi8ESFpI_LIsPuLV-pv4`
- **Domains:** `spotify[.]com`, `em[.]spotify[.]com`, `wl[.]spotify[.]com` (click-tracking subdomain)
- **Attachment SHA-256:** `N/A`

## 3. Investigation Steps
1. Checked the display sender (`no-reply@spotify.com`) and confirmed external images and scripts were blocked by default.
2. Inspected raw headers (`received-spf: pass` for `em.spotify.com` from `159.183.114.182` and `X-MS-Exchange-Organization-SCL: -1`).
3. Copied the CTA link without clicking and confirmed it uses Spotify's `wl[.]spotify[.]com` tracking domain; offer wording (SGD pricing, 31 Dec 2026 cutoff) matched standard promo framing.

## 4. Containment & Recommendations
- No blocking required; archive or delete if unwanted.
- If a similar email ever shows SPF/DKIM/DMARC failures or redirects off-domain, reclassify as phishing and block the sender/domain.
