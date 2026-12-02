# gatewaydentalep.com (Gateway Family Dental, El Paso) — launched 2026-12-02

Batch 3. Account owner William D. (Bill). Registrar + DNS: GoDaddy (ns73/ns74.domaincontrol.com), delegated access.
Client approval: Yes (sheet row 139). Duplicate row 124 carries a stale Hold ("sync doctor updates before cutover").
That sync is done: ticket 51905141040 closed 12-02, and the Worker matches live Webflow (Melo/Fromm removed,
Dr. Lopez added, /dr-indhira-melo → /).

## Zone (re-created 2026-12-02 ~19:15 UTC; the old pending zone was purged in the ~12-01 cleanup)

Zone id `01d09554f7ac20cd5ebb6cd5606f3983`, status pending. **Nameservers: elle.ns.cloudflare.com, rodney.ns.cloudflare.com**
(same pair the sheet lists). Records imported by Cloudflare's scan, all DNS only, checked against public DNS:

- A @ 198.202.211.1 and CNAME www cdn.webflow.com (Webflow pair; removed at launch)
- MX ×5 Google (aspmx 1, alt1/alt2 5, alt3/alt4 10)
- TXT @ `v=spf1 include:dc-aa8e722993._spfm.gatewaydentalep.com ~all` + the `dc-aa8e722993._spfm` sub-record
  (`v=spf1 include:_spf.google.com ~all`, present: PITFALLS #8 not an issue here)
- TXT @ google-site-verification ×2; TXT _webflow one-time-verification
- CNAME promo → edge.redirect.pizza (Judith's promo redirect; leave alone)
- CNAME _domainconnect → _domainconnect.gd.domaincontrol.com

Probed and absent publicly: DKIM (google/default/selector1/2/k1/s1), _dmarc, mail/webmail/autodiscover/ftp, DNSSEC (no DS).
Compared against Chris's GoDaddy zone export (2026-12-02 19:10) with `tools/zonecheck.py`: 14/14 records match,
nothing missing, nothing extra.

Preflight: everything passes except "zone pending" (title, tel 915-336-8531, CANONICAL_HOST www, sitemap on domain,
no WAF/Bot Fight, no forwarding rules, no HubSpot aliases).

## Launch (2026-12-02)
Chris switched the nameservers at GoDaddy to elle/rodney ~19:20 UTC; activation_check → zone active 19:22.
Fresh preflight all OK; cutover 19:23 UTC with tools/launch.py (write check, Webflow pair deleted, www + apex attached).
Rollback: remove the two Worker custom domains; recreate A @ 198.202.211.1 and CNAME www cdn.webflow.com (DNS only).

Verified 19:25 UTC (Webflow headers gone within ~2 min): apex 301 → https://www (path + query kept), http → https,
www 200 from the Worker (title matches workers.dev), sitemap/robots 200, unknown path 404, both custom domains attached,
MX ×5 unchanged, promo. still ends on its landing page (promo-gatewaydentalep.dentist-near-me.com, "El Paso Dental Specials").

Sheet not updated (broker blocked by the "Migrated" column): Q = Yes needed on row 139; delete duplicate row 124 (stale Hold).
