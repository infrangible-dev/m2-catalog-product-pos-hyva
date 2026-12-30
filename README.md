# Infrangible Catalog Product POS Hyvä

Shows the point of sale of `infrangible/m2-catalog-product-pos` on product pages in stores with a Hyvä theme: the value
of the attribute, no quantity field and no **Add to Cart** button for products that cannot be bought online, and the
configured button instead.

## How it works

- Simple products are rendered by the server, without JavaScript.
- For configurable products, the value and the button change with the selected variant.
- Layout changes are in `hyva_` layout handles, so stores with other themes in the same installation are not affected.
- Inline scripts are registered with the Content Security Policy of Hyvä, so the module also works with the CSP
  version of the theme.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-catalog-product-pos`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-pos` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-product-pos-hyva
bin/magento module:enable Infrangible_CatalogProductPOSHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product POS Hyvä is licensed under the MIT License - see the LICENSE file for details.
