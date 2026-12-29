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
