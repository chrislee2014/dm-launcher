# CNAME-path records (Cloudflare for SaaS), prepared 2026-12-30

For clients keeping their nameservers. Method: OUTSIDE-DNS-LAUNCH.md. Custom hostnames created with TXT validation; saas-router already routes each www hostname to its site Worker.

**Step 1 (now, no visible change):** add the two TXT records below at the DNS host. Once Cloudflare shows the hostname and certificate active, step 2 is safe with zero downtime.

**Step 2 (launch, only after we confirm step 1 is active):**
- `www` CNAME: change `cdn.webflow.com` to `sites.dentalmarketing.com`.
- `@` (bare domain) A: change `198.202.211.1` to the IP Redirect Pizza shows after its redirect `<domain>` -> `https://www.<domain>` (301, path + query forwarding) is added.
- Change nothing else. Email records stay as they are.

Host names below are relative to the domain (most DNS hosts add the domain automatically). The `_acme-challenge` values can be renewed by Cloudflare if they sit unused for a long time: re-check before sending.

## sweetpeasmiles.com
DNS host: GoDaddy. Custom hostname id `bcd117b3-9269-4ee2-a1a0-6e74aa71fbbe`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `ddd60255-4b4c-4aed-9138-e34b5d050a09` |
| 1 | `_acme-challenge.www` | TXT | `B_uJ6aNfujefZLClFqMbGSpI0oWdvipmF77iI5q27H0` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

Sweetpea notes: the old site header shows (281) 643-0706, which the new build does not have (it has 566-6160 and 609-3384). Judith to confirm before launch. promo. points at StackPath, leave it.

## firstchoicedentalky.com
DNS host: Squarespace (Google Domains). Custom hostname id `64b7a57e-9316-4b70-b461-73a37c7c7f77`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `418f7ba8-79c2-4655-9b91-7c7227a5929e` |
| 1 | `_acme-challenge.www` | TXT | `Y0KxwW7bJ-oi1rirPWIVvvkVTa5QzqF2XXZsjGYieeg` |
| 1 | `_acme-challenge.www` | TXT | `dScy0Kzx3g7qLHhlKzp181jy6X5Yqi-qGX3ap5ssL38` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

## lifetimedentalbaldwin.com
DNS host: GoDaddy. Custom hostname id `65c2fd5d-52d9-4e94-a4e7-9747e0a42391`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `28eda6d6-e6ba-4c20-9341-40f664a0b9a9` |
| 1 | `_acme-challenge.www` | TXT | `PELUGIeZAzQ6Gy3T2N3HweTEH9kkR22LgrehdCbQSto` |
| 1 | `_acme-challenge.www` | TXT | `vfk6m7-7ySIMBoeLjsOJci3wMCtQg_Wo9kGw-rK-rrs` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

## laperledental.ca
DNS host: GoDaddy. Custom hostname id `77cd7da3-6413-4bb0-aef2-9382652a8356`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `0af11b8d-8e90-49ec-bffa-63e3564c9956` |
| 1 | `_acme-challenge.www` | TXT | `vjbq-5anytYKo-3CPBQe1aksA0W_MbaPUzeTcCIjSN4` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

## masseyfamilydental.ca
DNS host: Squarespace (Google Domains). Custom hostname id `4bb4f21c-09e8-4013-8cf5-8bd3b60ccc6f`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `25af5eaf-0ebb-4156-9d8a-967e00f65e7a` |
| 1 | `_acme-challenge.www` | TXT | `mREwypKQCnK5vzSWd_SSF_PD7gTGja2ZmgyzSKKbspY` |
| 1 | `_acme-challenge.www` | TXT | `vWSNnH0OdRfiasAYCkPKeDejEpx7z8JMGkYxvCYsoTc` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

## nestfamilydental.com
DNS host: Wix. Custom hostname id `7c0f90e0-df6f-4dc9-b572-f7f1143dcb9e`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `29c7f54b-0ba2-4f3d-ba25-0622de8e8705` |
| 1 | `_acme-challenge.www` | TXT | `DgcZ29YKb3lY3ye7gT8IJtYZ1MH3oM66xzdI2fPs2Is` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

Nest notes: Wix DNS. Confirm Wix lets the client change the bare-domain A record; if not, the bare domain stays on Wix/Webflow and only www moves.

## gracedentalsmiles.com
DNS host: Cloudflare (client's own account). Custom hostname id `bfe7d162-5bbc-4370-9999-6ff805561057`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `5b68042b-14f0-4c68-9db3-6908d0083926` |
| 1 | `_acme-challenge.www` | TXT | `l7kCvoTEDOIi_B_iDvwOu6ZHP2MmAmSCJdEwFpdP1vs` |
| 1 | `_acme-challenge.www` | TXT | `yEjRQDoZtHgNVpoKxsg89q-76xuJLFVFArtjIJNvTro` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

Grace notes: the zone is on a Cloudflare account that isn't ours, with the proxy ON (so its real records are hidden). In their Cloudflare, the `www` CNAME must be **DNS only (grey cloud)**, and the bare domain record must be DNS only pointing at Redirect Pizza. The Worker `gracedentalsmiles-com` has CANONICAL_HOST empty; should be `www.gracedentalsmiles.com` (Judith).

## drkevinherring.com
DNS host: Wix. Custom hostname id `e34bdbdb-424a-4526-b064-aa3df7c9aaf0`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `f3a69d74-cbf6-417a-8726-b48e717cfac9` |
| 1 | `_acme-challenge.www` | TXT | `SZUp5STXeLIh7aKpewvSf7Z3wD9ALZKu7UJGxTzRwRQ` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `cdn.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `198.202.211.1`) |

Kevin Herring notes: Wix DNS (bare-domain change may not be allowed). visit. and promo. also point at Webflow; visit. redirects to the home page today and Judith wants that kept, so leave both untouched until Webflow is cancelled. Old pending zone 2c7356a4… deleted 2026-12-30 (Chris OK).

## familydentalcarealliston.com
DNS host: Hover. Custom hostname id `41c78441-9ef6-493a-ae2b-3554a2fab034`.

| Step | Host | Type | Value |
|---|---|---|---|
| 1 | `_cf-custom-hostname.www` | TXT | `a2691426-e7f4-4bcb-b769-481c173e2119` |
| 1 | `_acme-challenge.www` | TXT | `_eXZxkNzc3YCltZs0HIz9lntgPaRPO9tcjoJ7Ydz70g` |
| 1 | `_acme-challenge.www` | TXT | `odEQheWolP6nUPsdpVTPeaQYJmyDdfyxuk-LyNkoXWM` |
| 2 | `www` | CNAME | `sites.dentalmarketing.com` (was `proxy-ssl.webflow.com`) |
| 2 | `@` | A | `89.106.200.1` (Redirect Pizza, added by Judith) (was `75.2.70.75` and `99.83.190.102` (both go)) |

Alliston notes: Hover DNS. Uses the newer Webflow targets, so the rollback values differ from the others. promo. is on Redirect Pizza, leave it. Old pending zone 71b487c1… deleted 2026-12-30 (Chris OK).
