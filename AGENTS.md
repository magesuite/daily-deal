# MageSuite_DailyDeal

## Overview

- Module: `MageSuite_DailyDeal`
- Namespace: `MageSuite\DailyDeal`
- Package: `creativestyle/magesuite-daily-deal`
- GitLab repo: `magesuite/daily-deal`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`, `Magento_CatalogRule`: product attributes, price index select, price pools
  - `MageSuite_Discount` (composer requirement, not sequenced): `Helper\Discount::getSalePercentage()`
  - not sequenced but used: `Magento_ConfigurableProduct`, `Magento_Quote`, `Magento_Checkout`, MSI (`Magento_InventorySalesApi`, `Magento_InventoryIndexer`), `MageSuite_ProductTile`, `MageSuite_ThemeHelpers`, `Smile_ElasticsuiteCatalog` (autocomplete attributes in `etc/di.xml`)
  - theme-creativeshop: `components/dailydeal` (countdown) and `daily-deal-teaser`; `src/MageSuite_DailyDeal/layout/catalog_product_view.xml` overrides the PDP layout
- Admin config: MageSuite tab, section `daily_deal`
- ACL: `MageSuite_DailyDeal::config_daily_deal`
- Config reader: `Helper/Configuration.php`, offer data in `Helper/OfferData.php`

## Summary

Time-limited "daily deal" offers for simple and configurable products: a product gets an offer price, a from/to window and an optional quantity limit, a cron switches the offer on and off, and while it runs the offer price is used in the price index, on tiles and PDP (badge, old price, countdown) and in the cart. The cart logic caps the discounted quantity at the offer limit (extra quantity is added at the regular price), decreases the limit after orders, removes ended offers from active carts and blocks reordering of deal items.

## Features

### 1. Offer attributes and activation cron

- Entry: cron `daily_deal_refresh` every minute (`etc/crontab.xml`) -> `Cron/DailyDealRefresh.php`; CLI `dailydeal:refresh [store_id]` (`Console/Command/DailyDealRefresh.php`, `CommandList` in `etc/di.xml`); both call `Service/OfferManager::refreshOffers()` per store incl. admin
- Config: `daily_deal/general/active` (default `0`), `use_qty_limitation` (`0`), `allow_backorders` (`0`, default scope only)
- DB: store-scope product attributes `daily_deal_enabled`, `daily_deal_price`, `daily_deal_from`, `daily_deal_to`, `daily_deal_limit`, `daily_deal_initial_amount` (legacy `Setup/InstallData.php`, `Setup/UpgradeData.php`); the five main ones are copied to quote items (`etc/catalog_attributes.xml`)
- Logic:
  - `daily_deal_enabled` is a status flag managed by the cron, disabled in the product form (`Ui/DataProvider/Product/Form/Modifier/DisableField.php`); admins set price, window and limit
  - switched on when now (UTC) is inside from/to, limit not 0 and salable qty >= 1 (or backorders allowed); switched off when outside the window, limit reached 0 or qty < 1
  - every change reindexes `catalog_product_price` and `catalogsearch_fulltext` for the product, cleans product cache tags + `virtual_category`, and the cron cleans tag `daily_deal_teaser`
  - switching off deletes the deal item from all active quotes (`Model/ResourceModel/Offer::getItemsByProductId()`)
- Gotchas:
  - offers start/end with up to one minute delay (cron granularity)
  - salable qty is read from the MSI stock index table (`inventory_stock_<id>.quantity`, summed over children for configurables) in `Service/SalableStockResolver.php`; reservations are not subtracted
  - with `allow_backorders` the offer collection joins `cataloginventory_stock_item.backorders` (HAAR-3892)

### 2. Offer price in pricing and the price index

- Entry:
  - price types `offer_price` / `final_price_without_daily_deal` (catalog pool) and `configurable_offer_price` (configurable pool), virtual types in `etc/di.xml`
  - observer `prepare_catalog_product_index_select` -> `Observer/UpdateProductFinalPrice.php` (global `etc/events.xml`), using `Model/OfferPriceIndexer.php` to join attributes by link field
  - `Plugin/Framework/Pricing/Render/UseConfigurableOfferPriceForProductsWithDailyDeal.php` (`beforeRender`, sortOrder 10) renders `configurable_offer_price` instead of `final_price` for configurables with an active deal
- Logic:
  - `OfferPrice` is a `BasePriceProviderInterface`, so the base/final price becomes min(regular final price, offer price) while the offer is active
  - the index observer rewrites `min_price`, `max_price`, `final_price` to the deal price when `daily_deal_enabled = 1` and the deal price is lower
  - `FinalPriceWithoutDailyDeal` = min of all price types except base, final and the two offer prices; used for the struck-through "old price" and the old discount
- Gotchas:
  - offer price applies only when lower than the current final price (also in the cart: `min($finalPrice, $offerPrice)`)

### 3. Cart and checkout handling

- Entry:
  - observer `sales_quote_product_add_after` -> `Observer/AddOfferToCart.php` (`etc/frontend/events.xml`) -> `Service/DailyDealApplier.php`
  - plugins (global `etc/di.xml`, sortOrder 10 unless noted): `GroupOfferItems` (`aroundRepresentProduct` on quote item), `UpdateOfferInCart` (`beforeUpdateItems` on `Checkout\Model\Cart`), `RecalculateCartOnCartView` (`beforeExecute` on cart page, sortOrder 1), `VerifyOfferInCheckout` (`aroundPlaceOrder` on `QuoteManagement`)
  - observer `sales_model_service_quote_submit_success` -> `Observer/DecreaseOfferUsage.php`
- Logic:
  - deal items carry quote item option `is_daily_deal` (also in `info_buyRequest`) and a custom price; deal and regular items of the same product are kept as separate lines
  - with qty limitation, qty above the limit is moved to a second line at the regular price with a notice; for configurables the limit counts all lines of the product in the cart
  - after the order, `daily_deal_limit` is decreased by the ordered qty (saved at store 0); reaching 0 switches the offer off
  - place order with an invalid deal item switches the offer off, shows an error and returns `false` instead of an order ID
- Gotchas:
  - `AddOfferToCart` calls `exit` when the requested qty is not available at all (`InvalidArgumentException`); the notice only appears on the next page
  - `RecalculateCartOnCartView` re-applies deal prices and saves the cart on every cart page view

### 4. Reorder protection

- Entry: `Plugin/DisableReorderingOffer.php` (`aroundAddOrderItem` on `Checkout\Model\Cart`), `Plugin/Quote/Model/Quote/PreventReorderingDailyDealOffer.php` (`aroundAddProduct` on `Quote`, only for actions `sales_order_reorder` and `sales_order_create_reorder`)
- Logic:
  - order items bought as a deal are silently skipped on reorder (frontend and admin)

### 5. Storefront display (KRG-2705, MGS-5509)

- Entry: `view/frontend/layout/catalog_product_view.xml` (countdown `daily_deal_pdp`, deal price block, PDP badge), `product_tile.xml` (tile badge, discount badge, counter, old price), `catalog_product_prices.xml` (renderers for `final_price_without_daily_deal` and `configurable_offer_price`); `Block/Product.php`
- Config: `daily_deal/general/product_tile_display`: `none` (default), `badge`, `badge_counter`
- Logic:
  - `Helper/OfferData::prepareOfferData()` builds the data for templates (deal flag, items left, from/to timestamps, prices, discounts) and memoises it on the product as `daily_deal_offer_data`
  - "items left" = min(`daily_deal_limit`, salable qty) when qty limitation is on; with backorders the limit alone
  - configurables: `AddDailyDealPrices` and `AddDailyDealPricesToJsonConfig` (`etc/frontend/di.xml`) add `dailyDealOldPrice` / `dailyDealPrice` to the swatch/option price JSON read by theme-creativeshop's swatch renderer
  - `Plugin/ProductTile/Block/Tile/Container/DailyDealPriceContainerMix.php` adds `cs-product-tile__price--dailydeal-countdown` to the tile price wrapper for `badge_counter`
- Gotchas:
  - templates escape little; keep new output escaped
  - other packages read the deal attributes: magesuite-content-constructor-frontend (daily deal teaser, product carousel), magesuite-content-constructor-admin, Elasticsuite autocomplete

## Known inaccuracies

- `etc/changelog.xml` ends at 2.4.0 (2024); later changes (MGS-5509, MGS-5726, MGS-5727, MGS-5795) are not listed, and versions and dates are out of order (2.1.2 dated before 2.1.1, 2.2.1 before 2.1.9)
- `module.xml` sequence lacks `MageSuite_Discount`, `MageSuite_ProductTile`, `Magento_ConfigurableProduct`, `Magento_Quote`, `Magento_Checkout` and MSI modules used by the code
- `daily_deal_enabled` attribute note still says "works only for simple products"; configurables are supported since KRG-2705
- `Block/Product.php` default template `MageSuite_DailyDeal::product.phtml` does not exist; every layout sets its own
- legacy `Setup/InstallData.php` / `UpgradeData.php` instead of data patches
- `Ui/DataProvider/Product/Form/Modifier/Datetime.php` has `'dateFormat' > 'Y-m-d'` (comparison, not array key), so the date format option is never set
- `README.md` only links to Confluence

## Tests

- `Test/Integration/`: add to cart (simple, configurable, related product), qty limit and regular-price split, limit decrease after order, offer selection and activation, backorders, offer data and counter, price types and index observer, configuration helper
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-daily-deal/Test/Integration/` (run as in `mgs-cli`)
- Not covered: reorder protection, ended-offer removal at place order, cart page recalculation
