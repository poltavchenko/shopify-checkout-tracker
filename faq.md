---
layout: default
title: "FAQ"
lede: "What is known, what is not, and what to do. Plain language, with sources."
lang: en
slug: faq
permalink: /faq/
alt: /uk/faq/
---

## What is known

<details markdown="1">
<summary>What happened?</summary>

In October 2026, on some Shopify stores, shoppers who clicked Checkout were sent to a fake payment page on another domain. Card details were collected there, then the shopper was sent back to the real checkout. Sources: [Roman Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [Very Bad Panda](https://verybadpanda.dev/blog/fake-register-shopify-checkout-hijack/).

</details>

<details markdown="1">
<summary>Was Shopify hacked?</summary>

The reported attacks ran on storefronts through third-party apps and redirected shoppers before the genuine Shopify checkout. That does not establish whether Shopify's infrastructure was compromised. We have not independently assessed it; as of 21 Oct 2026 we had not found a separate merchant statement from Shopify about this checkout incident. Sources: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [Swym](https://www.getswym.com/resources/security-response).

</details>

<details markdown="1">
<summary>How did the code get onto stores?</summary>

In confirmed cases, through an app's settings: a field like "custom JS" that the app fetches from its own server and runs on the page. The theme code could stay clean. Sources: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack), [statements summary](https://romanzipp.com/blog/statements-from-companies-involved-in-shopify-checkout-hijack).

</details>

<details markdown="1">
<summary>Which apps have confirmed an incident?</summary>

For the October checkout redirects: Hulk Product Options, Selleasy and Swym Wishlist Plus. Qikify and [Fast Bundle](https://fastbundle.co/updates-on-security-attack/) published separate July incident reports. Orichi reported a separate September incident. Aftersell reported a separate October incident and said it did not involve phishing. See the [tracker]({{ '/tracker/' | relative_url }}) for the full list and statuses.

</details>

<details markdown="1">
<summary>Why does my own test show nothing?</summary>

The script analyzed by Zipp sets a browser-session flag after redirecting a visitor, so a repeat test in the same session may show nothing. Test in a new private window every time. Other scripts may behave differently. Source: [Zipp](https://romanzipp.com/blog/shopify-hit-with-phishing-attack).

In a separate study across multiple platforms, [Guardio Labs](https://site.guard.io/labs/cartjacked---one-in-195-online-shops-we-scanned-was-hijacked) found that some attacks appeared only for particular visitor profiles. One clean visit cannot rule out an attack. The study does not link those cases to the apps in this tracker.

</details>

<details markdown="1">
<summary>My orders look normal. Am I fine?</summary>

Not necessarily. After the fake page, shoppers were sent back to the real checkout, so orders could look normal in the admin. Source: [Shopify Community 700903](https://community.shopify.com/t/customers-redirected-to-cloned-checkout-that-captures-card-details-anyone-else-affected/700903).

</details>

<details markdown="1">
<summary>An app I use was delisted. Was I hacked?</summary>

A delisting on its own proves nothing. [HeyApps lists {{ site.data.heyapps.counts.delisted }} delisted apps in the catalog snapshot]({{ '/apps/' | relative_url }}) captured at {{ site.data.heyapps.captured_local }}, including one of Shopify's own. Delisting also does not remove the app from your store. Run the checklist and ask the vendor. Sources: [HeyApps](https://heyapps.dev/apps/delisted?sort=reviews), [Taylor Page](https://www.linkedin.com/posts/tr-page_ive-been-slow-to-say-much-about-the-shopify-activity-7518335672353726464-7KxG).

</details>

<details markdown="1">
<summary>Should I uninstall the app just in case?</summary>

Check with the vendor first. Swym's 20 Oct FAQ says pausing access does not delete wishlist data. On 27 Oct at 14:41 UTC, Swym reported access open to all merchant stores and a third-party audit in progress. Boost asks merchants not to uninstall and reinstall. Temporarily turn off a suspicious app embed in the theme editor while you investigate. Sources: [Swym FAQ](https://www.getswym.com/resources/wishlist-plus-incident-faq), [Swym status](https://status.getswym.com/), [Boost status](https://status.boostcommerce.net).

</details>

<details markdown="1">
<summary>What has Shopify done?</summary>

In October Shopify published a [security check for app developers](https://shopify.dev/changelog/blog/build-more-secure-apps-with-shopify-s-ai-toolkit-security-check) and [new security guidance](https://shopify.dev/changelog/blog/securing-your-app-together).

Shopify moved the first deadline for network access declarations to **8 Dec 2026**. For in-scope public apps without a declaration, Shopify will reject deploys and App Store submissions from that date. It will delist them and block new installs from 1 Jan 2027. Existing installs keep working. For in-scope custom apps installed outside the developer’s organization, Shopify will reject deploys from 8 Dec and block external installs from 1 Jan until every in-scope app declares its network access. [Shopify changelog](https://shopify.dev/changelog/posts/network-access-declarations-are-now-required-for-apps-that-run-on-the-online-store)

**1 Dec 2026.** Shopify requires expiring offline tokens for Admin API requests from newly created custom apps, including merchant-created apps. Custom apps created before that date can keep their existing offline tokens. [Shopify changelog](https://shopify.dev/changelog/posts/expiring-offline-access-tokens-required-for-new-custom-apps-as-of-december-1-2026)

From 20 Nov 2026, Shopify’s IP allowlist rule applies to public apps that call the Admin API. Apps without an allowlist are delisted, blocked from new installs and flagged in Settings > Apps. Existing installs keep working. Shopify’s rule explains a possible reason for delisting. This tracker has no app-by-app attribution for those removals. [Shopify App Security](https://shopify.dev/docs/apps/build/security)

Shopify lists a separate 1 Jan 2027 deadline for public apps that still use non-expiring offline access tokens. It says those apps will be delisted and blocked from new installs. Existing installs will keep working at that stage. [Shopify App Security calendar](https://shopify.dev/docs/apps/build/security#timeline)

</details>
<details markdown="1">
<summary>My store asks "Are you sure you want to leave?" on an external link. Was my store hacked?</summary>

Not by itself. Shopify’s 23 Oct update says links to sites it identifies as malicious are blocked, suspicious sites may trigger confirmation, and other sites open directly. The message alone does not establish a hack or prove the destination is safe. Store domains and their subdomains in Shopify admin, its checkout, Shopify pages and popular social networks are excluded.

Investigate when it names an unfamiliar website or appears on a button that should keep shoppers on your store, such as Add to cart or Checkout. Review recently installed or updated apps and your theme code. Contact Shopify Support with the page, the destination and a screenshot. Shopify says link protection is on for all online stores; independent coverage and any link to the checkout incident remain unverified. Sources: [Shopify changelog](https://changelog.shopify.com/posts/new-protection-against-unexpected-redirects), [Shopify Help Center](https://help.shopify.com/en/manual/online-store/menus-and-links/leave-store-confirmation).

Shopify documents **Online Store > Preferences > Trusted domains** for external sites you know and trust. A trusted domain includes its subdomains. A confirmation can still appear if the browser does not indicate that the customer followed a link from your store. [Shopify Help Center](https://help.shopify.com/en/manual/online-store/menus-and-links/leave-store-confirmation#manage-trusted-domains)

</details>

## Not known yet

- Exactly how the code got into each app, and whether it is one campaign.
- The full list of apps and how many stores were affected.
- Why most of the delisted apps were removed.
- Where the redirect came from on stores that had none of the known apps.

## If you find something

1. Do not enter anything on the suspicious page and do not visit the phishing domains.
2. Save evidence: screenshots, the full page address, date and time, which apps and app embeds are on.
3. Temporarily turn off suspicious app embeds or put the storefront behind a password.
4. Contact Shopify Support and the app vendor. Ask in writing for the incident window, the code that ran and the domains.
5. Talk to your payment provider. If customer data may have reached third parties, assess your notification duties with a lawyer (in the EU, GDPR [Art. 33](https://eur-lex.europa.eu/eli/reg/2016/679/) and [Art. 34](https://eur-lex.europa.eu/eli/reg/2016/679/)).

## For shoppers

If you typed card details on a payment page with an unfamiliar address, contact your bank. Swym says payments through Shop Pay, PayPal, Google Pay and similar wallets were not affected the same way in its incident. Source: [statements summary](https://romanzipp.com/blog/statements-from-companies-involved-in-shopify-checkout-hijack).
