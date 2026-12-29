# Launches 2026-12-23

- souderton-dental.com + alias soudertondental.com (both registered via SiteGround/Tucows, DNS was SiteGround).
  - Zones created by hand (jump_start off): main zone copies the 3 records (Webflow A/CNAME, _dmarc TXT; no MX). Alias zone: proxied AAAA 100:: on @ and www + Single Redirect to concat("https://www.souderton-dental.com", path), 301, query kept.
  - Roxy switched NS to cash/tia in SiteGround; activation_check flipped both active in ~3 min.
  - Preflight OK, phones match (215-484-1300), launched. Verified: www 200 no x-wf, apex 301, alias apex/www/path 301 to www.souderton-dental.com.
  - Sheet: broker execution 80482 (all_rows).
- Unlaunched-domains report (54 rows) built from the sheet + HubSpot; corrected no-access list sent to Roxy and Judith.

## 2026-12-29: sunridgedentalcareabq.com zone
- Zone e65184fa776b5fa519420cbc230876f9 created (cash/tia), records copied from the eNom host records = public DNS: 2 Webflow A (75.2.70.75, 99.83.190.102), www CNAME proxy-ssl.webflow.com, google-site-verification TXT, 5 Google MX. All DNS only. No DNSSEC.
- Chris switching NS at eNom.
- No Worker for this domain. HTTPS on it already fails before the switch (TLS internal error from Webflow: no certificate), so it is effectively down today. The practice's live site is www.sunridgeteeth.com (Worker sunridgeteeth-com, same title and phone 505-375-6175). Likely an alias to 301 there; awaiting confirmation.

## 2026-12-29: bloomingsmileschicago.com zone
- Zone 1f495d4435a8326d9dc677a6d62e677c created (cash/tia). Records copied from Roxy's Moniker export, which matched public DNS exactly: A @ 198.202.211.1, www + visit CNAME cdn.webflow.com, 6 MX (Google + mx-verification 15), SPF (google + paubox), google-site-verification, paubox._domainkey DKIM (2-string TXT). All DNS only. No DNSSEC.
- Worker bloomingsmileschicago-com ready (CANONICAL_HOST www, phone 773-365-9309). Roxy has Moniker access; waiting on her NS switch.
- bloomingsmilesdentalstudio.com: confirmed already live on our CF (elle/rodney, Worker, 224-231-4638), as Judith said. Roxy's export for it is stale (Webflow) and was not used.

## 2026-12-29: creek75.com zone
- Zone 7784ef4090eaf40f93d7ac17c8162678 created (elle/rodney, matching the sheet). Domain at GoDaddy, NS on another CF account (clyde/kia), records there are DNS only so public DNS shows real values: A @ 198.202.211.1, www/visit/promo CNAME cdn.webflow.com, MX 0 creek75-com.mail.protection.outlook.com, SPF (outlook + sendinblue), Sendinblue-code, _dmarc, mail._domainkey + default._domainkey DKIM. All DNS only, TXT verified byte-for-byte. No autodiscover / M365 DKIM selectors exist publicly.
- Worker creek75-com exists. Row on Hold (QA): don't launch until cleared. Asked Roxy for an export from the old CF account to catch names public DNS can't list.

## 2026-12-29: greatsmilefamilydentistry.com zone (Chris asked)
- Zone 3150ae3c27226d037bdb0b280e14f181 created (cash/tia), matching the sheet's NS. Domain at GoDaddy, DNS at SiteGround. Sheet row 97: client hadn't approved NS change (wanted to add records themselves), Buildouts No, no Worker. Chris chose the normal zone path anyway.
- Records copied from public DNS, all DNS only: apex A 75.2.70.75 + 99.83.190.102, www + visit CNAME proxy-ssl.webflow.com, SiteGround hosts mail/ftp/autoconfig/autodiscover/ssh A 35.206.107.55, 5 Google MX, SPF, _dmarc, default._domainkey DKIM (TXT verified). No CAA/AAAA.
- Not launchable until the build exists. Don't use the outside-DNS (SaaS) path for this domain now that a zone exists.

## 2026-12-29: donato.ai + medspamarketing.com zones (Judith's 12-23 ticket in #technology-requests)
- donato.ai: zone 4efc7d3a98f19a802f25a7028dd9cc7a (cash/tia). NS today GoDaddy ns07/ns08 (Bill's account). Copied: A @ 198.202.211.1, www CNAME cdn.webflow.com, 6 MX (Google + mx-verification 15), 4 apex TXT (twilio, asv, google-site-verification, openai). Worker donato-ai ready.
- medspamarketing.com: zone 13e1e67e8192eacacbc22991c065e1dd (cash/tia). NS today another CF account (lovisa/ricardo), registrar GoDaddy (Bill). Copied: A @, www CNAME cdn.webflow.com, app CNAME medspamarketing.iconnode.com, HubSpot DKIM hs1/hs2 CNAMEs, 5 Google MX, SPF + dc-aa8e722993._spfm, _dmarc, 2 google-site-verification. Worker medspamarketing-com ready. Old-zone export still wanted.
- All DNS only, TXT verified. No DNSSEC on either. Webflow domains must be removed from the Webflow sites at the switch (Judith/Bill).
- 2026-12-29 later: Chris supplied the old medspamarketing.com zone export. Added the 19 records public DNS couldn't show, keeping each record's proxied setting: m, onboarding (proxied), try (proxied, Webflow IP), mobile (CNAME proxy-ssl.webflow.com), help (HubSpot), report (clientseoreport), _domainconnect, 3 Amazon SES DKIM + ACM validation under app., Mailgun (mg MX x2, SPF, pic DKIM, email.mg CNAME), SendGrid front-mail (MX + SPF), fnt._domainkey. Re-diff: zone matches the export except apex CNAME cdn.webflow.com kept as A 198.202.211.1 (same target, launch.py expects the A).
- Before Bill cancels Webflow: try. and mobile. still point at Webflow and need a destination from Judith.
