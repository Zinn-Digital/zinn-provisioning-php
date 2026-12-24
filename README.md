# Any other billing system

One file, no dependencies, no panel. Drop
[`ZinnProvisioning.php`](ZinnProvisioning.php) into your own codebase.

```php
require_once 'ZinnProvisioning.php';

$zinn = new ZinnProvisioning(getenv('ZINN_API_KEY'));

// When an order is paid:
$orgId  = $zinn->account('customer-4211', 'Acme Ltd');            // once per CUSTOMER

// ⛔⛔ NOT OPTIONAL, AND SKIPPING IT COSTS YOU THE WHOLE INVOICE. A client account has no
// plan until you set one, and a site provisioned without one carries no plan at all: your
// wholesale statement is built from your clients' live subscriptions, so no line is raised
// and Zinn bills you NOTHING while the hosting runs; your client gets no allowances; and
// there is nothing for an upgrade to change. The site provisions and serves perfectly, and
// nothing at either end reports any of it (D17700). `provision()` refuses without it.
$subId  = $zinn->plan($orgId, 'wp_basic');                        // once per CUSTOMER

// ⛔ The 5th argument is the STACK and the platform requires one. It defaults to
// 'wordpress'; pass 'woocommerce', 'php', 'static', 'node', 'one_click', 'headless_cms',
// 'nextcloud' or 'owncloud' for anything else. An omitted stack is a 422 and no order can
// succeed without it (D17360).
$siteId = $zinn->provision(
    'service-9915', $orgId, 'acme.com', 'mainstream', 'wordpress', '', '', $subId
);
// Store $orgId against your customer and $siteId against your service.

// When an invoice goes unpaid:
$zinn->suspend($siteId, 'INV-2026-114 unpaid');

// When they pay:
$zinn->unsuspend($siteId);

// When they cancel:
// Reads the site's own domain back and sends it as the typed confirmation the platform
// requires. A bare DELETE is a 422 and cancels nothing (D17363).
$zinn->terminate($siteId);   // schedules a deletion; read pending_deletion_at

// When they click "log in to my hosting" — mint it on the CLICK, never on page render:
header('Location: ' . $zinn->signInLink($siteId));
```

A second service for the same customer on the **same** plan needs no second `plan()` call —
it is a no-op and safe to repeat: a reseller plan has no site or client limit, so the extra
site needs nothing more. On a **different** plan it is refused: replacing the live plan would leave one of the
two services unbilled. Sell both on the same plan, or use a separate client account.

Everything the WHMCS module's buttons do, from your own code (P7-218):

```php
$zinn->packages($siteId);                    // the plans this service can move to
$zinn->package($siteId, 'business');         // upgrade or downgrade its package
$zinn->phpVersion($siteId, '8.4');           // switch PHP
$zinn->password($siteId, $newPassword);      // set the WordPress administrator's password
$zinn->purgeCache($siteId);
$zinn->backup($siteId);                      // take a backup now
$all = $zinn->allServices();                 // every service you provision, all pages, for an import
$networks = $zinn->networks();               // P7-231: Footprint-Free CDN + DNS networks, by real name
$cdn = $zinn->cdnStatus($siteId);            // ['on' => false, 'reason' => 'customer_chose', ...]
$regions = $zinn->regions('mainstream');     // P7-230: ['' => 'Any region', 'eu-de' => 'Falkenstein (DE)', ...]
$move = $zinn->regionMove($siteId);          // current, targets, blocked, fee (what the next move costs you)
$zinn->moveRegion($siteId, 'us-va');         // start the move; refused in words when it cannot start
```

P7-231: `cdn_vendor` and `dns_vendor` are taken on `footprint_free` only (a 422 on every other
line). `networks()` lists each by real name with `''` ("chosen for you") first, never "none": a
Footprint-Free site always has a CDN, so do not send `cdn_tier` there. `cdnStatus()` gives the
platform's `off_reason` code when the CDN is off; show it to your client in words.

P7-230: Footprint-Free has no region choice. The first move of a site in 12 months is free;
after that `regionMove()['fee']` states the move fee added to YOUR statement at your wholesale
price (`reseller_amount_minor`, `reseller_currency`). Your client is never charged by us.

`provision()` also takes placement options (`region`, `cdn_vendor`, `dns_vendor`, `cdn_tier`) as
a fourth argument; anything else is refused before the call.

Selling SEO and AI products to your clients (docs: [`../README.md`](../README.md)):

```php
$prices   = $zinn->extraPrices('GBP');                 // your cost, your price, your margin
$purchase = $zinn->orderExtra($orgId, 'ai_visibility_market', 'invoice-line-981');
$zinn->stopExtra($orgId, $purchase['purchase_id']);    // when the client cancels
```

`orderExtra()` always sends `billed_to: reseller`, so the product bills to you at your cost and
never to the client's card. ⛔ If you call the endpoint yourself, never leave `billed_to` out:
the platform's default charges the client's saved card.

Before your first order you need a reseller plan — sites your clients order are hosted under
it (there is no site or client limit; fair use is counted in storage and visits for your
tier), and an order placed without one is refused with _"This organization has no hosting
plan"_. That is not an integration fault.

Not writing PHP? The same six calls as `curl` are in the reseller guide at
<https://zinndigital.com/kb/reseller-api-getting-started>, and every endpoint is in the reference at
<https://zinndigital.com/developers/api>.

Read [`../README.md`](../README.md) before you start — the two idempotency rules and the three
answers you must not flatten into two are there, and each of them costs real money.

## Hear about changes as they happen (webhooks)

When we change one of your clients' services on our side (suspended, released, deleted, a new
package, provisioning finished or failed, a domain registered or expiring), we can POST it to
an address you own, so your panel never shows a state we have already changed. Subscribe once
with `POST /v1/reseller/webhook-subscriptions` (`{"endpoint": "https://…", "events": []}`, empty =
every event). The answer carries the signing secret **once**: store it. We then send one signed
verification POST; answer it with any 2xx and the subscription becomes `active`.

Check every POST before you act on it, with the raw body exactly as it arrived:

```php
$raw = file_get_contents('php://input');
if (!ZinnProvisioning::verifyWebhook($raw, getallheaders(), $secret)) {
    http_response_code(401);   // not from us, altered, or older than five minutes
    exit;
}
// The body is our envelope {id, type, topic, org_id, subject, text, html, data}; the event is
// its `data`: {id, type, occurred_at, data: {service_id, client_org_id, status, ...}}.
$event = ZinnProvisioning::webhookEvent(json_decode($raw, true));
$serviceId = $event['data']['service_id'] ?? '';   // the site id your panel stored
// De-duplicate on the X-Zinn-Delivery header: a retry of one delivery carries the same value.
http_response_code(204);       // answer within 10 seconds; do slow work after
```

The WHMCS module carries the same check as `\Zinn\WHMCS\Client::verifyWebhook()`. Delivery is
at least once, so keep `GET /v1/reseller/services` as a daily reconcile: a missed POST heals.
`GET` lists your subscriptions and `DELETE /v1/reseller/webhook-subscriptions/{id}` removes one.

## The API key

Exactly **ten** permissions, the library's own list in [`api-permissions.json`](api-permissions.json)
(every call it makes and what each needs):

| Permission              | Why                                                                            |
| ----------------------- | ------------------------------------------------------------------------------ |
| `org.create`            | **Create a client account on the first order.**                                |
| `sites.create`          | Provision a site.                                                              |
| `sites.view`            | Checked by the terminate call, with `sites.delete`.                            |
| `sites.delete`          | Terminate.                                                                     |
| `reseller.view`         | List your services and packages, read a service's usage, import your services. |
| `reseller.provision`    | Suspend, release, sign a client in, set their plan and change their package.   |
| `sites.panel_access`    | `password()`: set the WordPress administrator's password.                      |
| `hosting.php.manage`    | `phpVersion()`: switch the site's PHP version.                                 |
| `sites.cache.purge`     | `purgeCache()`: purge the site's cache.                                        |
| `hosting.backup.manage` | `backup()`: take a backup now.                                                 |

⛔ Do not grant `reseller.manage`: `reseller.provision` exists so a key in your own code does
not need it.

## Licence

GPL-2.0-or-later. Author: Neil Lock — CEO, Zinn Digital® Ltd — <https://zinndigital.com>
