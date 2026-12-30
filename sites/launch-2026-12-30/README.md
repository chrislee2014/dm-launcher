# 2026-12-30

- New active zones (from Cloudflare confirmation emails): breezedentalfairfax.com, ncprestigedental.com, copperriverdental.com were already launched by someone else today. Verified: www 200 from the Worker, apex 301 to www with the path kept. Breeze's Worker has CANONICAL_HOST empty, but its apex redirect works.
- bloomingsmileschicago.com: active since 12-29 17:27 UTC. Preflight passes (pf1.json). Not launched yet: the sheet row is still on Hold ("need access to domain", now moot). Waiting on Chris. visit. still on Webflow and needs a redirect after launch.
- sunridgedentalcareabq.com: active since 12-29, no build, still waiting on Judith.
- creek75.com: client's export (old CF account, 12-29) compared with our zone. Added offer CNAME cdn.webflow.com and _webflow TXT; zone now matches the export exactly (DKIM keys byte-for-byte). Safe for the client to switch. William confirmed the client approved the new design (Judith to merge bill-creek75-com into creek75-com); row still on Hold (QA).
- Reviewed Judith's 12-30 status list + diadentalstudio/mirrorimagedental request (read-only). Findings:
  - Pending zones in our account would conflict with the CNAME (SaaS) path: drkevinherring.com (2c7356a4ba42b2c126773c30ea354810) and familydentalcarealliston.com (71b487c1509b39e40eafd9a591c16eb8). Deletion needs Chris's OK.
  - gracedentalsmiles.com is on a Cloudflare account that isn't ours (corey/shubhi, proxied); the sheet's "CloudFlare - Dental Marketing" doesn't match.
  - Only one SaaS hostname exists today (www.robinwoodsmiles.com).
- Launched at Chris's go-ahead (~21:15 UTC): bloomingsmileschicago.com, aramdentalstudio.com, harbourdentalstudio.com (pf2.json, launch2.json). Phones matched old sites. Verified: www 200 from the Worker, apex + http 301 to www with path and query, robots points to sitemap.xml (200), MX unchanged. Sheet rows 95/101/103 updated (executions 85722-85724). Judith DMed. Roxy told creek75 records are complete.
- Open: visit.bloomingsmileschicago.com still on Webflow (Judith).
