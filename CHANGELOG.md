# Changelog

## 2.0.0

### Breaking changes

- Requires Magento 2.4.6 or newer, PHP 8.1 or newer and Hyvä Theme 1.3.11 or newer. Use version 1.x for older
  versions.
- Requires `infrangible/m2-catalog-product-pos` 2.0.
- Requires `infrangible/m2-catalog-product-swatches-hyva` 2.0. The button of configurable products is no longer rendered
  with a Handlebars template (`catalog-product-pos-button-template`).
- The button is a link instead of a button with a script; the button of simple products stays at its place in
  `product.info.additional` instead of being moved by a script.

### Changed

- The layout updates only apply to Hyvä themes.
- All values are escaped.
- The text of the button is also shown on small screens; before, the button was empty there.
- The quantity field is also hidden in Hyvä 1.4 and newer, and shown again when the selection is reset.
