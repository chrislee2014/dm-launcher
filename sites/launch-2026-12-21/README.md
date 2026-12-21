# Launches 2026-12-21

- cuspsmiles.com: Judith moved the build from Pages to a Worker. Preflight OK (pf1.json), phones match (512-948-3449), launched (launch1.json). www 200 without x-wf headers, apex 301 to www.
  - Sheet NOT updated: the n8n connector needs re-authorization. To do: P/Q = Yes + note on row 130.

- mariettaroswelldentist.com: Judith confirmed the `mariettaroswelldentist-com-webflow` Worker (static Webflow copy, ASSETS only, forms post to Basin) is the build until the January redesign. No CANONICAL_HOST possible, so:
  1. Zone Single Redirect rule (http_request_dynamic_redirect entrypoint, newly created): host eq apex -> concat("https://www.mariettaroswelldentist.com", path), 301, query kept.
  2. Webflow pair deleted, www + apex attached to the -webflow Worker.
  - Verified: www 200 without x-wf headers, apex 301 to www with path+query, sitemap 200, phone (770) 462-0646.
  - When the redesign ships as a standard Worker: re-point both custom domains and delete the redirect rule (the Worker handles it).
  - Sheet NOT updated (n8n re-auth): row 76 Q = Yes + note.
- visit. subdomains (Almeda, Better Life, Creative Smiles, Hwy6, Columbia, East Valley): already AAAA 100:: proxied + zone redirect rules to www (path kept), set up by someone else before today. No change needed.
