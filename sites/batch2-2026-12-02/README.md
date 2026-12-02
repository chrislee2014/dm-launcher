# Batch 2 launch, 2026-12-02 (14 sites, launched by Claude at Chris's request)

Judith reported these 14 migrated (Slack, 11:30 ET). The morning daily check had held them because the Workers still served the
template; by 17:10 UTC every Worker showed real client content. Nameservers were already on our cash/tia pair (switched 12-01).
Preflight with `tools/preflight.py` (all OK), cutover 17:14 UTC with `tools/launch.py` (write check, delete Webflow pair,
attach www + apex, auto-rollback): 14/14 launched, no rollbacks.

**Verified ~17:20 UTC:** non-canonical host 301 → canonical with path + query; http → https 301; canonical 200 from the Worker
(title matches workers.dev, no `x-wf-*` headers); sitemap 200; unknown path 404; both custom domains attached; MX unchanged.
For the first ~5 minutes the domains still answered from Webflow (cached DNS, PITFALLS #3); that cleared on its own.

**Sheet not updated:** the broker refuses writes since column M "Migrated" was inserted (see daily-2026-12-02). Q (Site Launched)
needs Yes on all 14 once the broker's column map is fixed or by hand.

**Follow-ups:** Smile Haus is apex-canonical by design (www → apex). Judith sets Hampstead's form redirect now that it's live.
figtreedentalstudio.com `visit.` CNAME still points at Webflow (Judith's redirect.pizza step, left alone).

| Domain | Canonical | Title on Worker | Old web records (rollback) | MX |
|---|---|---|---|---|
| bloomdentistryhtx.com | www.bloomdentistryhtx.com | Bloom Dentistry | Trusted Family Dentist in Sugar Land, TX | A bloomdentistryhtx.com 198.202.211.1 proxied=False; CNAME www.bloomdentistryhtx.com cdn.webflow.com proxied=False | |
| hampsteadpediatricdentistry.com | www.hampsteadpediatricdentistry.com | Pediatric Dentist in Hampstead, NC | Hampstead Pediatric Den | A hampsteadpediatricdentistry.com 198.202.211.1 proxied=False; CNAME www.hampsteadpediatricdentistry.com cdn.webflow.com proxied=False | |
| kennerdentalcompany.com | www.kennerdentalcompany.com | Trusted Dentist in Kenner, LA | Kenner Dental Company | A kennerdentalcompany.com 198.202.211.1 proxied=False; CNAME www.kennerdentalcompany.com cdn.webflow.com proxied=False | |
| peachysmilesnc.com | www.peachysmilesnc.com | Peachy Smiles | Family Dentist in Chapel Hill, NC | A peachysmilesnc.com 198.202.211.1 proxied=False; CNAME www.peachysmilesnc.com cdn.webflow.com proxied=False | |
| revivedentistrymi.com | www.revivedentistrymi.com | Revive Dentistry in Shelby Township, MI | Family Dentist in | A revivedentistrymi.com 198.202.211.1 proxied=False; CNAME www.revivedentistrymi.com cdn.webflow.com proxied=False | |
| rsdentalandimplants.com | www.rsdentalandimplants.com | Radiant Smiles Dental &amp; Implant Center | Pace, FL Dentis | A rsdentalandimplants.com 198.202.211.1 proxied=False; CNAME www.rsdentalandimplants.com cdn.webflow.com proxied=False | |
| smilehausdentalstudio.com | smilehausdentalstudio.com | Smile Haus Dental Studio | Coming January 2027 | Dyer, IN | A smilehausdentalstudio.com 198.202.211.1 proxied=False; CNAME www.smilehausdentalstudio.com cdn.webflow.com proxied=False | |
| sacredsmilestx.com | www.sacredsmilestx.com | Sacred Smiles | Trusted Dentist in Northlake, TX | A sacredsmilestx.com 198.202.211.1 proxied=False; CNAME www.sacredsmilestx.com cdn.webflow.com proxied=False | |
| mylakesidefamilydental.com | www.mylakesidefamilydental.com | Dentist in Hendersonville, TN | Lakeside Family Dental | A mylakesidefamilydental.com 198.202.211.1 proxied=False; CNAME www.mylakesidefamilydental.com cdn.webflow.com proxied=False | |
| orwigdentalco.com | www.orwigdentalco.com | Family Dentist in Indianola, IA | Orwig Dental Co. | A orwigdentalco.com 198.202.211.1 proxied=False; CNAME www.orwigdentalco.com cdn.webflow.com proxied=False | |
| spdentistry.us | www.spdentistry.us | SP Dentistry Brookshire TX | Trusted Family Dental Care | A spdentistry.us 198.202.211.1 proxied=False; CNAME www.spdentistry.us cdn.webflow.com proxied=False | |
| figtreedentalstudio.com | www.figtreedentalstudio.com | Fig Tree Dental Studio | Premier Dentist in Houston, TX | A figtreedentalstudio.com 198.202.211.1 proxied=False; CNAME www.figtreedentalstudio.com cdn.webflow.com proxied=False | |
| coastalsmilesca.com | www.coastalsmilesca.com | Modern Dentist in Costa Mesa, CA | Coastal Smiles | A coastalsmilesca.com 198.202.211.1 proxied=False; CNAME www.coastalsmilesca.com cdn.webflow.com proxied=False | |
| granddental.ca | www.granddental.ca | Grand Dental | Top Dentist in Surrey, BC | A granddental.ca 198.202.211.1 proxied=False; CNAME www.granddental.ca cdn.webflow.com proxied=False | |

Rollback per site: remove the two Worker custom domains, recreate the records above (DNS only). Full data: `preflight.json`, `launch.json`.

Also: `tools/preflight.py` now retries Cloudflare 429/5xx (parallel runs were getting rate-limited) and runs 4 workers instead of 7.
