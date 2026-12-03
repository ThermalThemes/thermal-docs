---
title: "Collection and filtering"
description: "Collection pages in Punchbowl: the colored top, the product grid, filters, sorting, pages or a load more button, and product cards."
---

# Collection and filtering

## The Collection section

The top shows the collection's title, its description and its image. Under it stand the number of products, the filters and the order, then the products.

- **Color scheme**. The color of the top. A collection with its own `custom.color_scheme` uses that. See [Product data](../product-data/#color).
- **Density**: products in a row on wide screens. Roomy (default) 3, Standard 4, Compact 5. Phones show 2.
- **Enable filtering** and **Enable sorting**. On by default.
- **Pagination**: Pages (default) or Load more button. 24 products are shown at a time.

You can add Text, Button, Custom Liquid and app blocks. They stand under the description. They are the same on every collection that uses the template.

The title, description and image are edited on the collection in the admin. Without an image, the words take the whole width.

## Filters

Filters are made in Shopify's free **Search & Discovery** app, not in the theme.

1. Install the app from the Shopify App Store.
2. Open it and go to **Filters**.
3. Add filters: availability, price, product type, vendor, options such as size and color, or metafields.

The **Filters** button opens them above the products. The results change without reloading the page. Chosen filters are listed above the results and can be removed one by one. Color swatches and images are shown where you set them up.

If you don't see a Filters button, check that **Enable filtering** is on, that filters exist in the app, and that this collection has products they apply to.

### Filters worth having

| Store | Filters |
| --- | --- |
| Food | Product type, price, availability |
| Skincare | A metafield for skin type, product type |
| Yarn | Color with swatches, a metafield for weight |
| Plants | A metafield for light, size, price |

You can create metafields of your own for filters. The theme doesn't need to know them.

## Sorting

Customers can sort by the orders Shopify offers, such as best selling, price and date. The first order is set on the collection in the admin.

## Product cards {#cards}

Every card shows the picture, the name, one line about the product, the price and, if you want, an add button.

- **The one line** is the `custom.subtitle` metafield, or the product type when that is empty.
- **Cut-outs** stand at their real size beside each other. See [Pictures](../pictures/#real-size).
- **Products with a color of their own** stand on it, and the cards meet edge to edge.
- **Very wide pictures**, such as a set in a row, take two places with Roomy and Standard.
- **The add button** is a theme setting. A product without options, or with one option, is added right away in the version the card names. Others have a "Choose" link. See [Theme settings](../customizing/#products).
- **Labels**: Sold out, and Sale when there is a higher compare-at price.

## Not included

The theme has no quick view and no endless scrolling.
