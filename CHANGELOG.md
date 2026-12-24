# Changelog

Every release is tagged `v<version>` on this repository and published at the same version in
the Zinn catalogue (`GET https://api.zinndigital.com/v1/plugins/zinn-provisioning-php`). The code reports its
own version in `MODULE_VERSION`, stamped from that tag at build time.

Newest first. Dates are UTC.

## 2026-12-24

- `regions()` lists the regions that can take a new site now (city and country, "Any region" first) for `provision()`'s `region` option; `regionMove()` reads where a site runs, where it can move and what the next move costs you; `moveRegion()` starts a move, checked first and keyed so a retry cannot start or bill a second one.
- `networks()` lists the Footprint-Free CDN and DNS networks by real name; `cdnStatus()` says whether a site's CDN is on and, when off, why.

## 2026-12-22

- `latestVersion()` and `updateAvailable()` tell an integration when a newer release is out.
- Each release tags this repository `v<version>` with `MODULE_VERSION` stamped to match, and ships this changelog.
- Change package, password, PHP version, purge cache, backup, import and placement methods.

## 2026-12-19

- Order SEO extras billed to the reseller, never the client card.

## 2026-12-18

- The webhook verifier reads the event inside the delivery envelope.
- The User-Agent carries the library release.

## 2026-12-17

- Every site status is mapped.
