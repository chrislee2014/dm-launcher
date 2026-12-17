# Launches 2026-12-17

| Domain | Worker | Notes |
|---|---|---|
| pinecreekdentalcalgary.ca | pinecreekdentalcalgary-ca | Zone was already active; preflight clean. |
| kronadentistry.com | kronadentistry-com | NS were switched to cash/tia but zone sat pending; an activation_check flipped it active. |
| pasadentaltx.com | pasadentaltx-com | Same as Krona. The 520 area code matches the old Webflow site, so it's correct. |

All three: Webflow pair removed, apex + www attached as Worker custom
domains, verified live (Webflow x-wf headers gone after the usual ~5 min of
cached DNS). Sheet marked via broker. The rollback record (deleted Webflow
records) is in launch-pc.json / launch-kp.json.

Gotcha: a "Sample Dental|555-" grep on a live page can match SVG path data
(e.g. "24.555-142"). Check the context before treating it as template content.

Not launched, still blocked:
- columbiafamilydentalcare.com: zone active, no Worker exists (Buildouts = No).
- drbeckford.com: zone active, Worker has no production deploy (workers.dev
  404, CANONICAL_HOST empty, Buildouts = No).
- The 11 remaining Batch 3 zones (and elpasooms, pineavenuesmiles): production
  builds are now deployed and pass content checks; only waiting on NS switch.
