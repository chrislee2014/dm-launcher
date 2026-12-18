# 13 sites staged for cutover, 2026-12-03 (Judith's list, 11:40 ET)

McCauley, Cusp, Creative Smiles, Dazzle, Essential, Fowler, Hwy6, Krona, Mayflower, Pasa, Simply Smile,
Tooth & Tox, Universal. All rows have Buildout = Yes; **none has client approval** yet; none was on our nameservers.

## Builds: NOT ready on production (Judith DM'd)
- 12 Workers: the real site is on **staging** (`staging-<worker>.dental-marketing.workers.dev`, real titles), but the
  production deployment is still the template (McCauley, Fowler, Krona, Simply Smile, Tooth & Tox, Universal: "Sample
  Dental", 555, sampledental.com sitemap) or empty/404 (Creative Smiles, Dazzle, Essential, Hwy6, Mayflower, Pasa).
  Latest production deploys 12-02 16:42–18:43 UTC; newer versions (21:02–21:26 UTC) were uploaded, not deployed. PITFALLS #1.
  CANONICAL_HOST is already set to www.<domain> on all 12.
- Cusp (Pages project `cuspsmiles-com`, source repo cuspsmiles.com): only a **preview** deployment
  (c4f1edf3, 12-02 21:24 UTC); no production deployment, so cuspsmiles-com.pages.dev is "Deployment Not Found".
  Cutover differs from the Worker runbook: add www + apex as Pages custom domains, point the records at the
  project, and add a www/apex canonical redirect rule (Pages has no CANONICAL_HOST).

## Zones re-created (the earlier pending zones were purged ~12-01). All pending, no DNSSEC on any domain.
Cloudflare scan imported the records; each zone was compared against public DNS (apex A/AAAA/MX/TXT, www, ~30 common
subdomains incl. DKIM selectors). No proxied records, GoDaddy SPF sub-records present where the SPF includes one.
Five missed records were added DNS only (comment "restored from public DNS 2026-12-03"): Google DKIM TXT on
cuspsmiles, kronadentistry, universaldentaltx; CNAME promo → edge.redirect.pizza on essential-dental, universaldentaltx.
Not yet compared against registrar zone exports (would catch subdomains public DNS can't reveal).

| Domain | Zone id | Nameservers | Notes |
|---|---|---|---|
| mccauleydental.com | a4830389590fc63b0186da024af9f1a5 | elle/rodney.ns.cloudflare.com | no MX; visit. → Webflow |
| cuspsmiles.com | 855ca69129d581ba881d4ef759255e38 | elle/rodney.ns.cloudflare.com | Pages, not a Worker; ActiveCampaign DKIM CNAMEs |
| creativesmilesvancouver.com | 132c4cddd4a61f3cccb1fa130191c29a | cash/tia.ns.cloudflare.com | GoDaddy Exchange email (autodiscover serverdata.net, email/webmail CNAMEs); visit. → Webflow |
| dazzledentaltx.com | 80568306955c7942d1e51b8581c19bb2 | elle/rodney.ns.cloudflare.com | pay. → GoDaddy paylinks |
| essential-dental.com | e98f77f1ec6e229788553a072cd29cbf | cash/tia.ns.cloudflare.com | pay. → GoDaddy paylinks |
| fowlerdentaltn.com | 117ce72b3860d6b427c011d212685d58 | cash/tia.ns.cloudflare.com |  |
| hwy6dentistry.com | 2d9ceadceefda7c6ad009a581c4805ce | elle/rodney.ns.cloudflare.com | no MX; visit. → Webflow |
| kronadentistry.com | edce0e02b5822bcdb52e07de26b42489 | cash/tia.ns.cloudflare.com |  |
| mayflowerdentalcare.com | 6d786be429a50d6e4e292747029ce317 | cash/tia.ns.cloudflare.com |  |
| pasadentaltx.com | 844a3c1c9941c687a926ef39ecf58c8e | cash/tia.ns.cloudflare.com | pay. → GoDaddy paylinks |
| simplysmiledentalstudio.com | 66dd46afe23105f84014a50bec8b5616 | cash/tia.ns.cloudflare.com | pay. → GoDaddy paylinks |
| toothandtox.com | 4d093c0a0f4f253a2fbe2e1ae581377f | cash/tia.ns.cloudflare.com | pay. → GoDaddy paylinks |
| universaldentaltx.com | cb85433fe0043a2f137cf1ee97e5ea9e | cash/tia.ns.cloudflare.com | Google Workspace (8 ghs CNAMEs) |

Risk: these zones will be purged again if they sit pending too long (that is what happened ~12-01). Switch them
within a couple of weeks or re-check they still exist before switching.

## Remaining, by owner
1. Judith: deploy each staging build to production (and a production deploy for Cusp).
2. Roxy: client approvals (none of the 13 has one).
3. Ignacio (back next week) or Chris: nameserver switch at the registrar to the pair above.
4. Claude / daily check: launch once the zone is active and production passes preflight. visit. records on
   McCauley, Creative Smiles, Hwy6 stay on Webflow until Judith repoints them (Redirect Pizza).


## 2026-12-18: creativesmilesvancouver.com checked against the GoDaddy export
The export had 10 records that the scan and the public-DNS check both missed, all added DNS only
(comment "restored from GoDaddy export 2026-12-18"): 6 Amazon SES DKIM CNAMEs (random selector names,
used by Archy), the archy-email-service MX + SPF TXT, a Squarespace verify CNAME, and _webflow.visit TXT.
Lesson: random-named records only show up in a registrar export, so request one for every domain
whose email goes through a third-party sender.
