# Launches 2026-12-23

- souderton-dental.com + alias soudertondental.com (both registered via SiteGround/Tucows, DNS was SiteGround).
  - Zones created by hand (jump_start off): main zone copies the 3 records (Webflow A/CNAME, _dmarc TXT; no MX). Alias zone: proxied AAAA 100:: on @ and www + Single Redirect to concat("https://www.souderton-dental.com", path), 301, query kept.
  - Roxy switched NS to cash/tia in SiteGround; activation_check flipped both active in ~3 min.
  - Preflight OK, phones match (215-484-1300), launched. Verified: www 200 no x-wf, apex 301, alias apex/www/path 301 to www.souderton-dental.com.
  - Sheet: broker execution 80482 (all_rows).
- Unlaunched-domains report (54 rows) built from the sheet + HubSpot; corrected no-access list sent to Roxy and Judith.
