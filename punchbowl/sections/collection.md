---
title: "Collection and filtering"
description: "Collection pages in Punchbowl: the colored top, products per row and per page, filters, sorting, product cards, badges, ratings and second images."
---

# Collection and filtering

## The Collection section

The top shows the collection's title, its description and its image. Under it stand the number of products, the filters and the order, then the products.

- **Products per row**: 3 (default), 4 or 5, on large screens. Phones show 2.
- **Enable filtering** and **Enable sorting**. On by default.
- **Products per page**: 12, 24 (default), 36 or 48
- **Pagination**: Pages (default) or Load more button
- **Color scheme**. The color of the top. A collection with a number in its Color scheme metafield uses that scheme. See [Color scheme](../product-data/#color).

You can add Text, Button, Custom Liquid and app blocks. They stand under the description. They are the same on every collection that uses the template.

The title, description and image are edited on the collection in the admin. Without an image, the words take the whole width.

## Filters

Filters are made in Shopify's free **Search & Discovery** app, not in the theme.

1. Install the app from the Shopify App Store.
2. Open it and go to **Filters**.
3. Add filters: availability, price, product type, vendor, options such as size and color, or metafields.

The **Filters** button opens them above the products. The results change without reloading the page. Chosen filters are listed above the results and can be removed one by one. Color swatches and images are shown where you set them up. Swatches in filters are always round.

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

Cards look the same in collections, search results and product recommendations. Their settings are under **Theme settings > Products**.

| Part | Setting |
| --- | --- |
| The image | **Product images**: Cut-outs or Photos. **Photo shape**: Square (1:1), Portrait (4:5) or Original. |
| A second image | **Show second image on hover**. For photos only, and not on phones. |
| One line under the name | **Line under the product name**: Subtitle or type, Vendor or None |
| Stars | **Show rating on product cards**. Needs a review app. |
| A badge | **Sale badge**: Sale, Percentage off or None |
| An add button | **Show an add button on product cards** |

More about cards:

- **Cut-outs** stand at their real size beside each other. See [Images](../pictures/#real-size).
- **Products with a color of their own** stand on it, and the cards meet edge to edge.
- **Very wide images**, such as a set in a row, take two places with 3 or 4 products per row. Photos do this only when **Photo shape** is Original.

### Badges {#badges}

A card shows one badge at most, in this order:

1. "Sold out", when nothing can be bought
2. Your own word from the product's Badge metafield (`custom.badge`), such as New. See [Badge](../product-data/#badge).
3. The sale badge, when there is a higher compare-at price

**Percentage off** shows text such as "20% off". It is worked out from the two prices on the card and rounded down. Below one percent it says "Sale".

The colors of the sale badge are **Sale** and **Text on sale** in **Theme settings > Colors**.

### Add or Choose {#add}

| Product | The button |
| --- | --- |
| One variant | Adds it |
| One option with two or three variants at different prices | Adds the first one available. The card names it. |
| Everything else, and products sold by subscription only | "Choose", and opens the product page |

## Not included

The theme has no quick view and no endless scrolling.
