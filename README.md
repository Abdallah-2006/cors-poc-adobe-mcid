# CORS PoC — Adobe Marketing Cloud ID leak (`as.axelspringer.com`)

Proof-of-concept demonstrating a **CORS misconfiguration** on `as.axelspringer.com`
(Adobe Experience Cloud ID Service) that allows **credentialed cross-origin reads**
of the visitor's Adobe Marketing Cloud ID (MCMID) from any origin.

## What it shows

- `GET https://as.axelspringer.com/id?d_visid_ver=4.4.0&d_fieldgroup=MC&mcorgid=...`
- `GET https://as.axelspringer.com/id`

Both are fetched with `credentials: 'include'`. If the endpoint reflects arbitrary
`Origin` headers together with `Access-Control-Allow-Credentials: true`, any website
can read the visitor's persistent cross-site identifier and the `s_vi` / `AMCV_*` /
`s_ecid` cookies scoped to `Domain=axelspringer.com`.

## Impact

A persistent, cross-site identifier tied to `axelspringer.com` visitors can be read
by any third-party origin — enabling cross-site tracking / privacy deanonymization
without the user's knowledge.

## Usage

Open `index.html` (or the GitHub Pages URL) in a browser. The page displays the
fetched IDs, or an `Error` if the server rejects the cross-origin request.

> Note: browsers refuse `Access-Control-Allow-Origin: *` combined with credentials,
> so the leak only reproduces if the server reflects the caller's origin.

## Disclosure

This PoC targets a live third-party production endpoint. If you intend to publish or
report it, follow responsible disclosure: notify the affected parties (Axel Springer /
Adobe) with the technical details before publicizing.
