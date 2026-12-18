# Launches 2026-12-18

Chris switched the nameservers at the registrars; zones went active (3 after an activation_check).
Each passed preflight, and phone numbers were compared old site vs new build (all identical).
Launched with tools/launch.py and verified: www 200 with no Webflow headers, apex 301 → www.

| Domain | NS | Sheet |
|---|---|---|
| almedadentalhtx.com | elle/rodney | marked |
| betterlifefd.com | elle/rodney | marked |
| carbonvalleydentalco.com | elle/rodney | REFUSED: duplicate rows 122/136 |
| citydentallimerick.com | cash/tia | marked |
| creativesmilesvancouver.com | cash/tia | marked |
| dazzledentaltx.com | elle/rodney | marked |
| dyersunnysmiles.com | elle/rodney | REFUSED: duplicate rows 123/137 |
| essential-dental.com | cash/tia | marked |
| fame-dental.com | elle/rodney | marked |
| fultondentists.com | elle/rodney | REFUSED: duplicate rows 121/132 |

Fame's "Coming Soon..." text is the empty doctor Fun Facts block; the old Webflow site has the
same placeholder, so it wasn't treated as a blocker.
visit. on Almeda, Better Life and Creative Smiles still points at Webflow.
Rollback records (deleted Webflow pair) are in launch4.json / launch5.json.

## Second batch (afternoon)

Chris switched NS; activation_check flipped all 7 zones active within a minute. All but Marietta
passed preflight; phone numbers old vs new identical (see Mountain Grove note). All had their
records checked against GoDaddy exports first (exact match; Marietta's MS= TXT differs only by
an escaped trailing tab). Launched and verified (www 200, no Webflow headers, apex 301 → www).

| Domain | NS | Note |
|---|---|---|
| hawriverdental.com | elle/rodney | |
| hwy6dentistry.com | elle/rodney | visit. still on Webflow |
| lakesidedentalgso.com | cash/tia | HubSpot said "launch under http://lakesidedentalgso.com/", but the old site already 301'd apex → www, so www canonical kept |
| mayflowerdentalcare.com | cash/tia | |
| monarchdentalstudio.com | elle/rodney | |
| mountaingrovedental.com | cash/tia | old Webflow CTA buttons used 432-300-7028; new build uses 845-295-1575 (flagged to Judith) |

**mariettaroswelldentist.com: held.** Zone active, still on the Webflow records (no outage).
The only Worker is `mariettaroswelldentist-com-webflow`, a raw Webflow export (data-wf-site markup,
self-hosted assets, only an ASSETS binding: no CANONICAL_HOST, so no apex/www redirect). Asked
Judith whether it's final. Also HubSpot's mariettaroswelldental.com → smileinstyledentists.com
redirect lives outside our account.

## Columbia Family Dental Care (afternoon)

- columbiafamilydentalcare.com: zone was already active (cash/tia) but had no Worker; held earlier today.
- Judith reported the buildout done. Preflight OK (pf7.json), phones match (443-830-3486), launched (launch7.json).
- Verified: www 200 without x-wf headers after ~1 min, apex 301 to www. visit. CNAME left on Webflow.
- Sheet row 69: P/Q = Yes, note appended (broker execution 76719).

## Afternoon sweep: zones Ignacio switched

Account scan found 7 zones activated this afternoon (no Worker domains yet) plus drbeckford (held this morning, production build since deployed), and 5 pending zones whose public NS already matched (activation_check flipped them in ~2 min).

- Launched (pf8/launch8): eastvalleydentistryaz, mountzionperiodontics, a-zdentalartstudio, rockvilledentalsuite, zaragozafamilydental, walterborofamilydentistry, youngsvillesmiles, drbeckford.
- Launched (pf9/launch9): simplysmiledentalstudio, simpsonsmilestudio, toothandtox, woodwayfamilydental.
- All verified: www 200 without x-wf headers, apex 301 to www, tel: numbers identical to the old sites.
- HOLD cuspsmiles.com: zone active, still on Webflow (no outage). No Worker; build is on Pages, needs the manual cutover.
- Sheet: P/Q = Yes + note on every row (all_rows covers the Zaragoza/Youngsville/Simpson duplicates); Cusp P only. Read-back confirmed.
- No registrar exports were checked for these 13; zones were compared against public DNS when created on 12-17.
- Still pending, NS not switched: rvcdentalsuite, myhillcrestdental, familydentalcarealliston, drkevinherring, universaldentaltx, elpasooms, pineavenuesmiles, mccauleydental, robinwoodsmiles (SaaS by design).
