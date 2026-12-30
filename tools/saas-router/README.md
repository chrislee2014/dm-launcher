# Outside-DNS launches (Cloudflare for SaaS)

For clients whose nameservers can't move to our Cloudflare (registrar we can't access, Wix plan, etc.).
Enabled on the **dentalmarketing.com** zone by Chris, 2026-11-19.

- **CNAME target / fallback origin:** `sites.dentalmarketing.com` (A 192.0.2.1, proxied; never served directly).
- **Routes on dentalmarketing.com:** `*dentalmarketing.com/*` → no Worker (exclusion: keeps every
  dentalmarketing.com hostname, incl. dni-script and recordings, untouched) and `*/*` → `saas-router`.
- **saas-router** (`worker.js`): maps custom hostname → service binding to the client's site Worker;
  unknown hostnames get 404. Deploy: `metadata.json` + `worker.js` multipart PUT to
  `/accounts/{id}/workers/scripts/saas-router`.

## Adding a client
1. `POST /zones/{dentalmarketing.com}/custom_hostnames` `{hostname:"www.<domain>", ssl:{method:"txt",type:"dv"}}`.
2. Add the hostname to `SITES` in worker.js and a `service` binding in metadata.json; redeploy.
3. Client DNS, phase 1 (no impact): TXT `_cf-custom-hostname.www` (ownership) + the `_acme-challenge.www`
   TXT values. Wait until the custom hostname's SSL is **active**.
4. Phase 2: `www` CNAME → `sites.dentalmarketing.com`; bare domain → registrar/DNS-host forwarding to
   `https://www.<domain>` (check it works over https). The site Worker needs CANONICAL_HOST=www.<domain>.

## Clients
| Domain | Custom hostname id | Status |
|---|---|---|
| www.robinwoodsmiles.com | b54fafd1-1966-489b-9293-4f971e6b582f | **live 2026-11-19 ~13:50 ET** (see below) |
| www.sweetpeasmiles.com | bcd117b3-9269-4ee2-a1a0-6e74aa71fbbe | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.firstchoicedentalky.com | 64b7a57e-9316-4b70-b461-73a37c7c7f77 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.lifetimedentalbaldwin.com | 65c2fd5d-52d9-4e94-a4e7-9747e0a42391 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.laperledental.ca | 77cd7da3-6413-4bb0-aef2-9382652a8356 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.masseyfamilydental.ca | 4bb4f21c-09e8-4013-8cf5-8bd3b60ccc6f | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.nestfamilydental.com | 7c0f90e0-df6f-4dc9-b572-f7f1143dcb9e | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.gracedentalsmiles.com | bfe7d162-5bbc-4370-9999-6ff805561057 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.drkevinherring.com | e34bdbdb-424a-4526-b064-aa3df7c9aaf0 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |
| www.familydentalcarealliston.com | 41c78441-9ef6-493a-ae2b-3554a2fab034 | hostname + route ready 2026-12-30, waiting on client TXT (step 1) |

## robinwoodsmiles.com launch notes (2026-11-19)

- Registrar GoDaddy (client account, no access); DNS at Network Solutions (worldnic). No MX.
- Chris made the phase-2 changes directly (skipped the phase-1 TXT records): `www` CNAME →
  sites.dentalmarketing.com; apex A → 89.106.200.1 (redirect.pizza: 301 → https://www.robinwoodsmiles.com,
  path + query forwarding, SSL by redirect.pizza).
- Hostname went active on the CNAME. SSL was on TXT validation, so switched it to **HTTP** validation
  (`PATCH ssl.method=http`); SSL.com issued ~8 min later. Lesson: if the client goes straight to the
  CNAME, use HTTP validation. Choosing the CA (google) is Enterprise-only.
- Visitors kept getting Webflow until the hostname went active, then the Worker; no error window seen.
- Verified: www 200 from Worker, http → https, apex http/https → www with path + query, robots/sitemap 200,
  404 on unknown path. Sheet P=Yes + note (O will stay blank: no nameserver switch). Judith DM'd.
- Rollback: www CNAME → cdn.webflow.com and apex A → 198.202.211.1 at Network Solutions (only while
  Webflow hosting is still active).

## Outage 2026-11-19: custom hostname went "moved", certificate deleted

Symptom: https://www.robinwoodsmiles.com failed the TLS handshake and http returned 409.
The custom hostname showed `status: moved` and SSL `deleted`, even though the www CNAME
still pointed at `sites.dentalmarketing.com`.

Fix: re-issue SSL on the custom hostname (PATCH `ssl` with `method: http`, `type: dv`).
It went active with a new certificate in about 75 seconds, and the site returned 200.

Suspected trigger: a stale, never-activated pending zone `robinwoodsmiles.com`
(0585e893f5f0c4422589ea75f3aba051) in the same account. Deleting it needs Chris's OK.
Until it is gone, check this hostname in the daily sweep.
