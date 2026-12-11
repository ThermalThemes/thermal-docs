---
title: "Product data"
description: "The product metafields Mammoth reads: exact namespace and key, type, an example, and what is shown when a metafield is empty."
---

# Product data

Mammoth works with standard Shopify product information: title, description, images, price, options, vendor and inventory. Nothing extra is required.

It can also read a few optional product metafields. Each adds something specific. When a metafield is empty, the theme leaves that part out.

## Summary

| Metafield | Type | Adds | When empty |
| --- | --- | --- | --- |
| `custom.spec` | Single line text | A line of facts, such as material and size, under the product's name | No line |
| `custom.spec_rows` | JSON | Facts for the Specifications and Product with details sections | Specifications shows no table for that product. Product with details shows no pins and no list |
| `custom.badge` | Single line text | Your own badge on the product page | Only Sold out or Sale badges show, when they apply |
| `custom.studio_note` | Rich text | A short note in large type, in the Large text section on the product page | That section is hidden for the product |
| `custom.set_products`, `custom.set_image`, `custom.set_pins`, `custom.set_name`, `custom.set_note` | See [Product sets](#product-sets) | The product's own set in a Shop the set section on its page | The section shows the products chosen in the theme editor |
| `custom.faq` | List of FAQ entries | The product's own questions in an FAQ section on its page | The section shows the questions written in the theme editor |
| `reviews.rating` and `reviews.rating_count` | Rating and Integer | The average rating and review count on the product page | The Rating block is hidden |

## How to create a metafield

1. In the Shopify admin, go to **Settings > Metafields and metaobjects**, and open **Products**.
2. Click **Add definition**.
3. Enter a name. Under **Namespace and key**, enter the value exactly as given below, for example `custom.spec`.
4. Choose the type given below and save.

The metafield then appears at the bottom of every product's page in the admin, ready to fill in. You can also fill metafields for many products at once with the bulk editor or a CSV import.

## `custom.spec` {#custom-spec}

- **Namespace and key**: `custom.spec`
- **Type**: Single line text
- **Example**: `Stoneware · 1.2 L`

A short line of facts, such as material and size. It shows in the label under the product wherever the theme lists it: on collection pages, search results and in sections. It also shows under the name on the product page, and in the cart.

Keep it under about 30 characters so it fits on one line. Put a middle dot (`·`) between two facts. A fact that is the same as one of the product's option values, such as a color, is then left out, because the label already names the variant.

**When empty**: the label shows the name, variant and price only.

## `custom.spec_rows` {#custom-spec-rows}

- **Namespace and key**: `custom.spec_rows`
- **Type**: JSON
- **Example**:

```json
[
  { "label": "Material", "value": "Stoneware", "x": 42, "y": 30 },
  { "label": "Capacity", "value": "1.2 L", "x": 60, "y": 55 },
  { "label": "Glaze", "value": "Matte white", "x": 35, "y": 72 },
  { "label": "Made in", "value": "Portugal" }
]
```

A list of facts about the product. Each entry has:

- `label`: the name of the fact.
- `value`: its value. Keep it short.
- `x` and `y`: optional. Used only by the Product with details section. They place that fact's numbered pin on the photo, as a percentage from the left edge (`x`) and from the top edge (`y`). `50, 50` is the center.

It is used in two places:

- **[Specifications](../sections/signature#specifications)**, when **Show rows from** is set to **The product**. Shows up to 24 rows. Mammoth's product page has this section, set this way.
- **[Product with details](../sections/signature#product-with-details)**. Shows up to eight rows, with a pin for each row that has an `x` and a `y`.

**When empty**: Specifications set to The product shows no table for that product. Rows you typed in the theme editor are not used in its place. Product with details shows the photo, the text and the add button without pins or a list.

**Getting the format right**: JSON is strict. Use straight double quotes, a comma between entries and none after the last one, and square brackets around the whole list. The Shopify admin tells you if the JSON is not valid when you save.

## `custom.badge` {#custom-badge}

- **Namespace and key**: `custom.badge`
- **Type**: Single line text
- **Example**: `New`

One short badge of your own, such as New, Made to order or Limited. It is shown by the **Badges** block on the product page, beside the Sold out and Sale badges.

**When empty**: only Sold out or Sale show, and only when they apply. With no badge at all, the block takes no space.

## `custom.studio_note` {#custom-studio-note}

- **Namespace and key**: `custom.studio_note`
- **Type**: Rich text
- **Example**: `Every base is signed and numbered in pencil under the foot.`

A sentence or two about the product, shown large in the **Large text** section on its page. Each paragraph starts a new line. Mammoth's product page has this section with its **Text** left empty, which is what makes it show the note. Type something in **Text** and every product shows that instead.

**When empty**: the section is hidden for that product.

## Product sets {#product-sets}

A **Shop the set** section in the product template can show a different set for each product.

- `custom.set_products`: a list of products, in pin order, up to five. Include the product itself if it is in the photo. The section shows when at least two of them can be bought.
- `custom.set_image`: a file, the photo of the whole set. Without one, the section's own image is used.
- `custom.set_pins`: a list of single line text, one position for each product in the same order, such as `42, 58` (percent from the left and from the top). Write `off` for a product that should have no pin.
- `custom.set_name`: single line text, the name of the set. It replaces the section's heading, and the line above it reads Shop the set.
- `custom.set_note`: multi-line text, a sentence or two under the heading. It replaces the section's own text.

**When empty**: the section shows the products chosen in the theme editor.

## `custom.faq` {#custom-faq}

- **Namespace and key**: `custom.faq`
- **Type**: a list of metaobject entries, using Shopify's standard **FAQ** definition (a question and an answer)

Shown by an **FAQ** section on that product's page, in the order of the list. The first question is open.

**When empty**: the section shows the questions written in the theme editor.

## `reviews.rating` and `reviews.rating_count` {#reviews}

- **Namespace and key**: `reviews.rating` and `reviews.rating_count`
- **Type**: Rating, and Integer
- **Example**: 4.6 out of 5, and 128

These are Shopify's standard review metafields. You do not usually create or fill them yourself: a review app that supports Shopify's standard review metafields fills them in as customers leave reviews.

They are shown by the **Rating** block on the product page, as a figure such as 4.6 / 5 followed by the number of reviews.

**When empty**: the Rating block shows nothing for that product.

## Other product details the theme uses

These are standard Shopify fields, not metafields.

| In the admin | Where it shows |
| --- | --- |
| **Compare-at price** | A struck-through price, the amount saved, and the Sale badge |
| **Unit price** | Under the price, for products sold by weight or volume |
| **Vendor** | The Vendor and type block on the product page, and the label under products when **Show vendor** is on in theme settings |
| **Product type** | The Vendor and type block on the product page |
| **Swatches on a product option** | Swatch dots on product cards and in the variant picker |
| **Variant images** | The image shown when a variant is chosen |
| **Inventory tracking** and **Continue selling when out of stock** | The Inventory status block |
| **Complementary products** (Search & Discovery app) | The Complementary products block and Product recommendations |
| **Selling plans** (subscription apps) | Subscription choices in Buy buttons |
| **Alt text on images** | Read by screen readers and search engines |
