# 2026-12-31

- donato.ai and medspamarketing.com: zones active (~12:11 / 12:14 UTC per Cloudflare emails). Someone else attached the Workers at ~12:07 UTC (apex + www replaced by proxied AAAA 100::, Workers custom domains donato-ai / medspamarketing-com). preflight HOLD (pf1.json) was only because the Webflow pair was already gone.
- Verified: www 200 from the Worker (no x-wf-region), apex + http 301 to www with path and query. All other records unchanged (medspa matches the old-zone export except apex/www; donato MX/TXT intact).
- Med Spa subdomains failing, none caused by the move: try. (proxied to Webflow, 525: Webflow has no cert for it), mobile. (DNS-only to Webflow, TLS internal error), app. (WhatConverts cert mismatch), report. (clientseoreport TLS error). Asked Judith whether try./mobile. need a destination before Webflow is cancelled.
- Confirmed in Judith's #technology-requests thread; told her the Webflow domains can be removed.
