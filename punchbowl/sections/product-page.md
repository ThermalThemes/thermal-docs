---
title: "Product page"
description: "The product page in Punchbowl: pictures, every block you can add, sizes with prices, the buying bar, and the sections below."
---

# Product page

The product page has the pictures on one side and a column of color with everything needed to buy on the other. These sections follow under it on the template that comes with the theme: Large text list, Product facts, Recipes with this product and Product recommendations. The first three fill themselves from metafields on the product and on your blog posts. A product with nothing to show there has none of them.

## The Product section

- **Color scheme**. The color of the buying column. A product with its own `custom.color_scheme` uses that. See [A color of its own](../product-data/#color).
- **Column split**: Wider media (default) or Equal

### Pictures

A fixed block that shows all media of the product: images, videos, YouTube and Vimeo videos, and 3D models. With more than one, small pictures stand under the large one, and customers can swipe.

- **Backdrop**. A plain surface seen from above, such as cloth or wood. Cut-outs lie on it, turned a little. Photos fill the area and cover it.

When a customer chooses a version with its own picture, the gallery goes to it.

### Blocks {#blocks}

Add, remove and reorder these in the buying column.

| Block | What it shows | Settings |
| --- | --- | --- |
| **Product vendor** | The vendor, as a link to its products | |
| **Collection link** | The first collection the product is in, as a link | |
| **Product title** | The title, as large as two lines allow | |
| **Description** | The product's description | |
| **Taste words** | The words and dots from `custom.taste` | |
| **Sizes with prices** | The versions as a list with a price for each | |
| **Variant picker** | The versions as buttons or menus | **Style**: Buttons (default) or Dropdown |
| **Product price** | The price, compare-at price, unit price, and a line about taxes and shipping | |
| **Quantity selector** | Plus and minus buttons | |
| **Volume pricing** | Prices by quantity, for B2B catalogs | |
| **Buy buttons** | Add to cart, subscription choices, and the recipient form of a gift card | **Show dynamic checkout buttons** (on by default) |
| **Pickup availability** | Where the product can be picked up. Shown only when local pickup is set up. | |
| **Text** | Your own text, the same for every product | **Text** |
| **Collapsible row** | A row that opens | **Heading** and **Text** |
| **Custom Liquid** | Code | **Liquid code** |
| App blocks | Blocks from your apps, such as reviews | Set by the app |

Product blocks also have a **Product** setting. Leave it as it is. It follows the product of the page.

### Sizes with prices, or Variant picker

Use one of the two, not both.

- **Sizes with prices** suits products with one option, such as size, and up to 12 versions. Each version is a row with its price and unit price. With swatches, more versions or more options, the block shows ordinary buttons.
- **Variant picker** suits products with several options. **Style** Dropdown saves room.

Sold-out versions are marked and can still be opened.

### The buying bar

When the add button has scrolled out of view, a bar with the name, version, price and an add button stands at the foot of the screen. Turn it off under **Theme settings > Products > Show a buying bar on product pages**.

### Quantity beside the button

When **Quantity selector** stands directly above **Buy buttons**, the two share one row. The button is then on the first screen more often. They stay apart on products with subscription choices or a gift card recipient.

## Examples

| Store | Blocks, in order |
| --- | --- |
| Food | Collection link, Product title, Description, Taste words, Sizes with prices, Product price, Quantity selector, Buy buttons |
| Skincare | Product title, Description, Taste words, Sizes with prices, Product price, Quantity selector, Buy buttons, and a Collapsible row for how to use it |
| Yarn | Product title, Description, Variant picker with color swatches, Product price, Quantity selector, Buy buttons, and a Text about matching dye lots |
| Plants | Product title, Description, Taste words for light and water, Sizes with prices, Buy buttons, Pickup availability |

## Different layouts for different products

Create another product template in the theme editor: open the page selector, choose **Products**, then **Create template**. Arrange it, and choose it on the product in the admin under **Theme template**.

## Not included

The theme has no reviews, size charts, wishlists or back-in-stock forms of its own. Apps can add them through app blocks.
