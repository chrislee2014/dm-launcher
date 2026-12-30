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

## Judith's list (started at Chris's go-ahead)
- Nameserver path: zones created from deep public-DNS probes (all DNS only, elle/rodney): beefamilydental.ca fe99d22fc8dd26cbd3d39c5084d8d435 (Microsoft 365 incl. autodiscover/Lync/SRV/Intune), jwfamilydentistry.com 7d2666edb2bc5415e7aa44bd351cb254 (Google, DMARC; stale _acme-challenge skipped), canyonwestdental.com 5911cbd6d9f8f111ed8e0de9bfe2a005 (Google + DKIM), diadentalstudio.com e5819ddf8d4efd150b7aad6f272c1bef (no MX, DMARC reject), mirrorimagedental.com 1b08e18904955f5434f483120726c244 (Google). promo. Redirect Pizza CNAMEs copied. GoDaddy/Squarespace exports still the safe check.
- CNAME path: custom hostnames (TXT validation) for www of sweetpeasmiles, firstchoicedentalky, lifetimedentalbaldwin, laperledental.ca, masseyfamilydental.ca, nestfamilydental, gracedentalsmiles; saas-router redeployed with all 8 bindings (Robinwood re-verified 200/301). Client records in CNAME-RECORDS.md.
- Waiting on Chris's OK to delete pending zones blocking the CNAME path: drkevinherring.com 2c7356a4ba42b2c126773c30ea354810, familydentalcarealliston.com 71b487c1509b39e40eafd9a591c16eb8.
- Builds checked (workers.dev): titles and phones match old sites. Sweetpea old header (281) 643-0706 missing from the new build; Grace Worker CANONICAL_HOST empty. Both to Judith.
- Chris OK'd deleting the two pending zones: drkevinherring.com (2c7356a4…, 15 records) and familydentalcarealliston.com (71b487c1…, 12 records). Both confirmed pending and never activated before deletion; record backups kept in the session scratchpad. Then created SaaS hostnames for both (TXT validation) and redeployed saas-router with all 10 bindings (Robinwood re-verified 200).
