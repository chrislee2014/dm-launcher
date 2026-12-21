# Launches 2026-12-21

- cuspsmiles.com: Judith moved the build from Pages to a Worker. Preflight OK (pf1.json), phones match (512-948-3449), launched (launch1.json). www 200 without x-wf headers, apex 301 to www.
  - Sheet updated after n8n re-auth (row 130, execution 78574).

- mariettaroswelldentist.com: Judith confirmed the `mariettaroswelldentist-com-webflow` Worker (static Webflow copy, ASSETS only, forms post to Basin) is the build until the January redesign. No CANONICAL_HOST possible, so:
  1. Zone Single Redirect rule (http_request_dynamic_redirect entrypoint, newly created): host eq apex -> concat("https://www.mariettaroswelldentist.com", path), 301, query kept.
  2. Webflow pair deleted, www + apex attached to the -webflow Worker.
  - Verified: www 200 without x-wf headers, apex 301 to www with path+query, sitemap 200, phone (770) 462-0646.
  - When the redesign ships as a standard Worker: re-point both custom domains and delete the redirect rule (the Worker handles it).
  - Sheet updated (row 76, execution 78575).
- visit. subdomains (Almeda, Better Life, Creative Smiles, Hwy6, Columbia, East Valley): already AAAA 100:: proxied + zone redirect rules to www (path kept), set up by someone else before today. No change needed.

## Afternoon check
- No new zone activations since 12-18. 8 zones still pending, none with matching NS: drkevinherring, elpasooms, familydentalcarealliston, mccauleydental, myhillcrestdental, pineavenuesmiles, rvcdentalsuite, universaldentaltx (robinwoodsmiles stays pending by design).
- Ignacio set GoDaddy forwarding: jonesdentistryfl.com -> www.fruitlandparkdentistry.com, elitedentistrytx.com -> www.kronadentistry.com. Verified apex/www on http and https: one 301 hop to the homepage. Deep paths (e.g. /about) 404 at GoDaddy (forwarding without path).
- Still on Webflow, unchanged since the 11-18 sweep, not in the migration sheet, no Workers: iliosdentaire, lucerodental, peppermintdentalvancouver, shinedentalva.
