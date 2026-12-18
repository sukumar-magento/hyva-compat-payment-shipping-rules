# Mage2Expert Payment & Shipping Rules – Hyvä Compatibility

Makes [Mage2Expert Payment & Shipping Rules](https://magentoexpert.co.in/extensions/payment-shipping-rules.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: payment and shipping restriction rules, conditions,
shipping-to-payment mapping, product restrictions, order placement checks, the admin and the APIs. Its
restrictions are applied on the server, so they already work on Hyvä: restricted payment methods are removed at
checkout (Hyvä's default Luma checkout fallback) and, with the "Hide" display mode, restricted shipping methods
are removed from the Hyvä cart "Estimate Shipping and Tax" block.

This module adds the missing piece for the "Show as unavailable with the restriction message" display mode
(Restricted Shipping Method Display):

- Hyvä's cart shipping estimate lists every rate it receives as a selectable option, including rates that
  are not available, so a restricted method appeared as a selectable rate with a zero price and no message.
  With this module, unavailable rates are left out of the radio list and their restriction messages are shown
  below the estimate, as on Luma.
- Hyvä's own cart template is not replaced: the module extends Hyvä's `initShippingEstimation` component, so
  theme customisations of the cart page keep working. No RequireJS is used.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Payment & Shipping Rules](https://magentoexpert.co.in/extensions/payment-shipping-rules.html) (`mage2expert/module-payment-shipping-rules`) 1.x
- Hyvä Theme 1.3 or later with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-payment-shipping-rules
bin/magento setup:upgrade
bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind && npm run build
bin/magento cache:flush
```

## Notes

- Checkout: keep `checkout/index` in the Hyvä theme fallback list (the Hyvä default). Hyvä Checkout
  (Magewire) is not supported.
- Other carriers' "unavailable" rates (for example a carrier set to show an error message when it does not
  apply) are shown the same way, matching Luma.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
