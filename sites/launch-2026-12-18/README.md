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
