# gatewaydentalep.com (Gateway Family Dental, El Paso) — staged 2026-12-02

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
Not yet compared against a GoDaddy zone export (Ignacio out this week): run `tools/zonecheck.py` on one before the switch
if possible, to catch subdomains public DNS can't reveal.

Preflight: everything passes except "zone pending" (title, tel 915-336-8531, CANONICAL_HOST www, sitemap on domain,
no WAF/Bot Fight, no forwarding rules, no HubSpot aliases).

## Next
1. Switch nameservers at GoDaddy to elle/rodney (Ignacio out until next week).
2. Launch: preflight + tools/launch.py, or the daily check once the zone is active. Clear the Hold on row 124 / delete the duplicate first, or the daily check skips it.
