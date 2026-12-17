# BigCommerce GA4 Ecommerce Tracker: GTM template

A Google Tag Manager tag template for BigCommerce Stencil stores. It pushes the GA4 ecommerce events to the dataLayer:

`view_item_list`, `select_item`, `view_item`, `add_to_cart`, `remove_from_cart`, `view_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info` and `purchase`

It reads BigCommerce's own data: the Big Open Data Layer (BODL) for what happened, and the Storefront Cart and Orders APIs for correct prices. The `purchase` value follows Google's spec (items after discounts, no tax or shipping), with `order_total` alongside. It can also add customer data for Google Ads Enhanced Conversions and Meta Advanced Matching.

## Before you install

- Turn on BigCommerce's data layer: **Settings > Data solutions > Show advanced settings > Turn on the data layer**.
- GTM must load on checkout and order confirmation. Install the container through Script Manager with Location **All pages**, or in the theme for those pages too.

## Install

1. In GTM, go to **Templates**, **Tag Templates**, **Search Gallery**, and add **BigCommerce GA4 Ecommerce Tracker**. Before the gallery listing is live: **New**, menu, **Import**, choose `template.tpl`, **Save**.
2. Create a tag from it and fire it on **Initialization - All Pages**.
3. Add a Custom Event trigger for the events above and a GA4 Event tag with **Send Ecommerce data** on.
4. Remove any older ecommerce script for the same store, or events will double count.

Full walkthrough: [iyrexmedia.com/bigcommerce-ga4-ecommerce-tracking-gtm](https://iyrexmedia.com/bigcommerce-ga4-ecommerce-tracking-gtm/)

## Fields

| Field | Default | What it does |
| --- | --- | --- |
| Customer data on purchase | Off | Off, Plain (for Enhanced Conversions) or Hashed (SHA-256). Plain or Hashed adds `user_data` and `meta_user_data` to `purchase` and clears them 5 seconds later |
| Purchase value | Net | Net (Google's spec) or Total (full order total). `order_total` is always sent |
| Test coupon codes | Empty | Orders with these codes push `purchase_test` instead of `purchase`, with no customer data |
| Health events | On | Pushes `bc_ecom_error` when BigCommerce data looks different than expected |
| dataLayer name, debug | `dataLayer`, off | Advanced |
| Tracker file | Pinned release on jsDelivr | Advanced. Change only the commit or tag after `@` |

## Permissions

- **Accesses global variables:** reads and writes `window.BC_ECOM_CONFIG`, the tracker's settings.
- **Injects scripts:** only `https://cdn.jsdelivr.net/gh/Iyke76/bigcommerce-gtm-ecommerce-tracker@*`, the tracker's own releases.
- **Logs to console:** only in debug and preview.

GTM's template sandbox can't subscribe to BODL or read the Storefront APIs, so the template sets the config and loads the tracker file. The tracker's code, tests and changelog are in [Iyke76/bigcommerce-gtm-ecommerce-tracker](https://github.com/Iyke76/bigcommerce-gtm-ecommerce-tracker) (MIT). The template is tested there too, against a stand-in for GTM's test API and the real tracker.

## Limits

- Stencil only. Headless and Catalyst stores don't have this checkout or BODL setup.
- Templates can't add an integrity hash to the script. The file is pinned to a release commit, so list that URL in your PCI DSS 6.4.3 checkout script inventory.
- A Content-Security-Policy on checkout that doesn't allow `cdn.jsdelivr.net` will block the tracker there. BigCommerce stores send none by default.
- Not yet verified on a live store: logged-in customers, variants with options, tax-inclusive pricing, multi-currency and themes other than Cornerstone. See the tracker's README for the full list.

## License

The template is licensed under Apache 2.0 (see `LICENSE`). The tracker it loads is MIT.

## Author

Iyke Abel, Iyrex Media. [LinkedIn](https://www.linkedin.com/in/iykeabel/) · [iyrexmedia.com](https://iyrexmedia.com/)
