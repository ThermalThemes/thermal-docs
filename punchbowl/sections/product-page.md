---
title: "Product page"
description: "The product page in Punchbowl: media and zoom, every block you can add, variants with prices, rating, stock, SKU, the buying bar, and the sections below."
---

# Product page

The product page has the product's media on one side and a column of color with everything needed to buy on the other. These sections follow under it on the template that comes with the theme: Large text list, Product facts, Made with this product and Product recommendations. The first three fill themselves from metafields on the product and on your blog posts. A product with nothing to show there has none of them.

## The Product section

- **Column widths**: Wider media (default) or Equal
- **Color scheme**. The color of the buying column. A product with a number in its Color scheme metafield uses that scheme. See [Color scheme](../product-data/#color).

### Product media

A fixed block that shows all media of the product: images, videos, YouTube and Vimeo videos, and 3D models. With more than one, small images stand under the large one, and customers can swipe.

- **Background image**. A plain surface photographed from above, such as cloth or wood. Product images with a transparent background lie on it, turned a little. Photos fill the area and cover it.
- **Let customers enlarge images**. A press opens an image over the whole screen. Another press makes it two and a half times larger. It works for images, not for videos and 3D models. The theme's product template has it on. In a new section it is off.

When a customer chooses a variant with its own image, the gallery goes to it.

### Blocks {#blocks}

Add, remove and reorder these in the buying column.

| Block | What it shows | Settings |
| --- | --- | --- |
| **Product vendor** | The vendor, as a link to its products | |
| **Collection link** | The first collection the product is in, as a link | |
| **Product title** | The title, as large as two lines allow | |
| **Rating** | [Stars and the number of reviews](#rating) | |
| **Description** | The product's description | **Show as a collapsible row** (off by default): customers open it under the heading "Description" |
| **Traits** | The words and dots from the Traits metafield (`custom.traits`) | |
| **Variants with prices** | [The variants with a price on each row](#variants) | |
| **Variant picker** | The variants as buttons or menus | **Style**: Buttons (default) or Dropdown |
| **Product price** | The price, compare-at price, unit price, and a line about taxes and shipping | |
| **Quantity selector** | Plus and minus buttons | |
| **Volume pricing** | Prices by quantity, for B2B catalogs | |
| **Buy buttons** | Add to cart, subscription choices, and the recipient form of a gift card | **Show dynamic checkout buttons** (on by default) |
| **Inventory status** | [Whether the variant is in stock](#inventory) | **Low stock line** |
| **SKU** | The SKU of the chosen variant. Without one, customers see nothing. | |
| **Pickup availability** | Where the product can be picked up. Shown only when local pickup is set up. | |
| **Text** | Your own text, the same for every product | **Text** |
| **Collapsible row** | A row that opens | **Heading** and **Text** |
| **Custom Liquid** | Code | **Liquid code** |
| App blocks | Blocks from your apps, such as reviews | Set by the app |

Product blocks also have a **Product** setting. Leave it as it is. It follows the product of the page.

### Rating {#rating}

Stars and a count, such as "12 reviews". They come from Shopify's standard review metafields, which a review app fills in. Products without reviews show nothing to customers, and a note in the theme editor says so. See [Reviews](../product-data/#reviews).

### Inventory status {#inventory}

One line for the chosen variant:

| The line | When |
| --- | --- |
| In stock | There is enough, or the variant doesn't track inventory |
| Only 3 left | The stock is at or below **Low stock line** |
| Available to order | The stock is at zero and you keep selling |
| Sold out | It can't be bought |

**Low stock line** is Off, 5 or fewer (default), 10 or fewer, or 20 or fewer. The number is your store's own stock.

### Variants with prices, or Variant picker {#variants}

Use one of the two, not both.

- **Variants with prices** suits products with one option whose prices differ, such as sizes, and up to 12 variants. Each variant is a row with its price and unit price. Colors with swatches, variants at one price and products with several options show as buttons.
- **Variant picker** suits products with several options. **Style** Dropdown saves room.

Swatches are set on the product option in the admin. **Theme settings > Headings and shapes > Swatch shape** makes them square or round.

Sold-out variants are marked and can still be opened.

### The buying bar

When the add button has scrolled out of view, a bar with the name, variant, price and an add button stands at the foot of the screen. Turn it off under **Theme settings > Products > Show a buying bar on product pages**.

### Quantity beside the button

When **Quantity selector** stands directly above **Buy buttons**, the two share one row. The button is then on the first screen more often. They stay apart on products with subscription choices or a gift card recipient.

## Examples

| Store | Blocks, in order |
| --- | --- |
| Food | Collection link, Product title, Description, Traits, Variants with prices, Product price, Quantity selector, Buy buttons |
| Skincare | Product title, Rating, Description, Traits, Variants with prices, Product price, Quantity selector, Buy buttons, and a Collapsible row for how to use it |
| Yarn | Product title, Description, Variant picker with color swatches, Product price, Quantity selector, Buy buttons, Inventory status, and a Text about matching dye lots |
| Plants | Product title, Description, Traits for light and water, Variants with prices, Product price, Buy buttons, Inventory status, Pickup availability |

## Different layouts for different products

Create another product template in the theme editor: open the page selector, choose **Products**, then **Create template**. Arrange it, and choose it on the product in the admin under **Theme template**.

## Not included

The theme has no written reviews, size charts, wishlists or back-in-stock forms of its own. Apps can add them through app blocks.
