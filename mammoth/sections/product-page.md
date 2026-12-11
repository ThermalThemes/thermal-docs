---
title: "Product page"
description: "The product page in Mammoth: the images, and every block you can add, reorder or remove."
---

# Product page

When you install Mammoth, the product page has these sections: **Product information**, [Large text](./signature#large-text) (it shows each product's Studio note), [Specifications](./signature#specifications), [Shop the set](./signature#shop-the-set), [FAQ](./signature#faq) and [Product recommendations](./standard#product-recommendations). You can remove or reorder all but the first, and add others, such as [Product with details](./signature#product-with-details).

The product page is one template for all products. What you type in a section here shows on every product. To show different facts, questions or sets for each product, use [product data](../product-data/).

## Product information

The product's images and a column of blocks with its name, price and buy buttons.

- **Layout**.
  - **One line** (default): the product and its name stand on one line across the page. With the **Images** block's **Stacked** layout, the other images follow in a row. Description, Text, Collapsible row and Custom Liquid blocks stand beside the buying details.
  - **Columns**: the images beside the buying details.
- **Column widths**. **Equal** or **Wider media** (default).
- **Color scheme**. Default: Scheme 1. Mammoth's product page uses Scheme 3.

### Images

**Images** is a fixed block: it cannot be removed or moved. It shows every image, video and 3D model you added to the product, with the chosen variant's image first. An image is never cropped. One with a transparent background stands on the line, as it does everywhere else in the theme.

- **Layout**. **Carousel**: one image at a time. **Stacked**: the images under each other, or with the **One line** layout, the first image beside the name and the rest in a row below. On large screens; phones always swipe. A new block starts with Carousel; Mammoth's product page is set to Stacked.
- **Show only the chosen variant's images**. Off for a new block, so every image shows. On hides the images that belong to other variants. Images that belong to no variant always show. It is on in Mammoth's product page.
- **Combine paired images**. Shows two images of a product in one place. See [Second view](#second-view).

When a customer chooses a variant that has its own image, that image moves to the first place. **Enlarge** opens an image larger than it is on the page. Videos, YouTube and Vimeo videos and 3D models use Shopify's own players.

#### Second view

Two images of one product taken from the same place can share one place on the page: a lamp unlit and lit, a chest closed and open.

1. Name the second file like the first with `-alt` at the end, for example `chest.png` and `chest-alt.png`. Add both to the product.
2. In the **Images** block, turn on **Combine paired images**. It is on in Mammoth's product page.
3. Add the **Second view** block to the product column. It is the button that switches between the two. Without it, the second image is not shown.

See [The Shelf and product images](../shelf/#image-sizes) for image sizes.

### Blocks

Add, remove and reorder these in the product column.

| Block | What it shows | Settings |
| --- | --- | --- |
| **Badges** | Sold out, or Sale when the variant has a higher compare-at price. Also your own word from the product's Badge metafield (`custom.badge`) | None |
| **Name and price** | Holds three blocks: **Vendor and type**, **Name** and **Price**. Remove or reorder them. Name also shows the product's Spec metafield. Price shows the compare-at price and the amount saved when the product is on sale, and the unit price when it is sold by measure | None |
| **Rating** | The rating and the number of reviews from a product review app, such as 4.6 / 5. Products without reviews show nothing | None |
| **Variant picker** | The product's options | **Style**: **Buttons** (default) or **Dropdown**. Values with a swatch set in the admin show the swatch in the Buttons style |
| **Second view** | A button that switches between two images of a product. Hidden when the chosen variant has no second image | **Button label**: what the second image shows, such as Open or On. Without one, it says Second view |
| **Quantity selector** | A quantity field with plus and minus buttons | None |
| **Volume pricing** | Prices by quantity, for stores that sell to businesses with volume pricing | None |
| **Buy buttons** | Add to cart, plus subscription options and the gift card recipient form where they apply | **Show dynamic checkout buttons**: on by default. Lets customers check out directly with a payment method they already use. Not shown on gift cards |
| **Inventory status** | One line: In stock, Low stock, Available on backorder or Out of stock | **Low stock line**: **Off**, **5 or fewer** (default), **10 or fewer** or **20 or fewer**. Shows Low stock once this few are left. The number is not shown |
| **Pickup availability** | Whether the variant can be picked up at your locations. Shows only when local pickup is set up | None |
| **Complementary products** | Up to three products you chose as complementary products in the Search & Discovery app | None |
| **Promises** | Up to four promises, such as delivery or returns | Holds **Promise** blocks: **Icon** (**None** by default), **Heading** and **Text** |
| **Description** | The product description | **Show as a collapsible row**: off by default. Closes a long description into a row that opens |
| **Text** | Any text you write, the same on every product | **Text** |
| **Collapsible row** | A heading that opens to show text: materials, care, shipping, returns | **Heading** and **Text** |
| **Custom Liquid** | An app snippet or your own code | **Liquid code** |
| App blocks | Blocks from apps you have installed, such as reviews or size guides | Set by the app |

Many of these blocks also have a **Product** setting. Leave it as it is: it is connected to the product of the page.

### Buying bar

Once the add to cart button has scrolled out of view, a bar with the product's name, price and **Add to cart** shows at the bottom of the screen. Turn it off under **Theme settings > Buying > Show a buying bar on product pages**.

### Tips

- **Swatches** are set on the product option in the Shopify admin, not in the theme. Once a color option has swatches, they show in the variant picker and on product cards.
- **Subscriptions** show in the Buy buttons block when a product has selling plans from a subscription app.
- **Gift cards**: a gift card product shows a form for sending it to someone by email.
- **Different layouts for different products**: create a second product template in the theme editor (the page selector, **Products**, **Create template**), arrange it differently, and assign it to products in the Shopify admin.
- **Facts for each product**: fill in the Specifications metafield. The [Specifications](./signature#specifications) section on the product page shows it. See [Product data](../product-data/).

## Product recommendations

See [Product recommendations](./standard#product-recommendations).

## Not included

Mammoth does not include quick view, recently viewed products or a back-in-stock form. Apps from the Shopify App Store can add these through app blocks.
