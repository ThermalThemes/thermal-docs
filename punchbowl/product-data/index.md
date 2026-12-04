---
title: "Product data"
description: "Every metafield Punchbowl reads, with the name to type in the admin, namespace and key, type, what it adds, and an example to copy for food, skincare, yarn and plants."
---

# Product data

Punchbowl works with ordinary Shopify products. It can also read a few metafields. All of them are optional. Where one is empty, customers see nothing in its place, and the theme editor tells you which metafield it looked for.

## All metafields

### Products

| Name | Namespace and key | Type | What it adds |
| --- | --- | --- | --- |
| Subtitle | `custom.subtitle` | Single line text | [One line](#subtitle) under the name on product cards |
| Badge | `custom.badge` | Single line text | [A word of your own](#badge) on the product card, such as New |
| Pack height | `custom.pack_height` | Dimension | [The real size](#size) of a cut-out |
| Pack width | `custom.pack_width` | Dimension | The same, by width. It is used when both are filled in. |
| Traits | `custom.traits` | Single line text, **List of values** | [A few words](#traits) for what the product is like |
| Uses | `custom.uses` | Single line text, **List of values** | [What it is good for](#uses), in large text |
| Facts | `custom.facts` | Single line text, **List of values** | [Facts](#facts) beside an image |
| Color scheme | `custom.color_scheme` | Single line text | The product's [own color](#color) |

### Collections

| Name | Namespace and key | Type | What it adds |
| --- | --- | --- | --- |
| Color scheme | `custom.color_scheme` | Single line text | The [color](#color) of the top of the collection's page |

### Blog posts

| Name | Namespace and key | Type | What it adds |
| --- | --- | --- | --- |
| List | `custom.list` | Single line text, **List of values** | [The shopping list](#list) |
| List products | `custom.list_products` | Product, **List of values** | The products of the lines marked with `*`, in the same order |
| Makes | `custom.makes` | Single line text | How much it makes |
| Time | `custom.time` | Single line text | How long it takes |

### Filled in by an app

| Namespace and key | Type | What it adds |
| --- | --- | --- |
| `reviews.rating` and `reviews.rating_count` | Rating, and Integer | [Stars and the number of reviews](#reviews). You don't create these yourself. |

## Create a metafield definition {#create-a-definition}

You do this once for each metafield. The steps below create Facts.

1. In the Shopify admin, go to **Settings > Metafields and metaobjects**.
2. Click **Products**. For the other tables on this page, click **Collections** or **Blog posts**.
3. Click **Add definition**.
4. In **Name**, type the name from the table: `Facts`.
5. Check **Namespace and key**. It must be exactly `custom.facts`. Shopify makes it from the name. If you type the names as they are in the tables, it is usually right.
6. Click **Select type** and choose the type from the table, here **Single line text**.
7. If the table says **List of values**, click **One value** and change it to **List of values**.
8. Leave the validation rules empty.
9. Click **Save**.

::: warning The key has to match
The theme looks for the namespace and key, not for the name. `custom.fact` is not found. Check **List of values** before you save as well: changing the type later can mean starting again with a new definition.
:::

## Fill in the values

1. Open a product, collection or blog post in the admin.
2. Scroll to **Metafields**.
3. Click the metafield and enter the value. In a list, each line is an item of its own.
4. Save.

To fill in many products at once, use Shopify's bulk editor or a CSV import.

## Subtitle {#subtitle}

`custom.subtitle`. One short line under the name on product cards. Without it, the product type is shown. **Theme settings > Products > Line under the product name** can show the vendor or nothing instead.

| Store | Example |
| --- | --- |
| Food | `finishing oil` |
| Skincare | `gel cleanser` |
| Yarn | `medium wool` |
| Plants | `for the dark corner` |

## Badge {#badge}

`custom.badge`. A word on the product's card. It takes the place of the sale badge. "Sold out" takes the place of both.

| Store | Example |
| --- | --- |
| Food | `New harvest` |
| Skincare | `New` |
| Yarn | `Last of this dye lot` |
| Plants | `Back in stock` |

The badge stays until you empty the metafield.

## Pack height and Pack width {#size}

`custom.pack_height` and `custom.pack_width`. How tall or how wide the whole image is in real life, shadow included. They are for images with a transparent background and make products stand at their real sizes next to each other. Fill in one of the two. [Images](../pictures/#real-size) explains when to use the width.

| Store | Example | Metafield |
| --- | --- | --- |
| Food | `27 cm`, an oil bottle | Pack height |
| Skincare | `8 cm`, a jar of cream | Pack height |
| Yarn | `16 cm`, a ball of yarn | Pack height |
| Plants | `17 cm`, a plant in a pot | Pack width |

## Traits {#traits}

`custom.traits`. A few words for what the product is like. They are shown by the **Traits** block on the product page.

An entry that ends in a score out of five is drawn as the word and five dots. Write a space before the score and a whole number from 0 to 5.

| Store | Example, one item to a line |
| --- | --- |
| Food | `Grassy`, `Peppery`, `Heat 2/5` |
| Skincare | `Thick`, `No scent`, `Richness 4/5` |
| Yarn | `Soft`, `Springy`, `Itch 1/5` |
| Plants | `Trailing`, `Light 2/5`, `Water 3/5` |

## Uses {#uses}

`custom.uses`. What the product is good for. Write short lines, because they are shown very large.

- A **Large text list** section on the product page shows up to five, when **Lines** is set to From the product.
- A **Shop by need** section with a single product shows the first three.

| Store | Example, one item to a line |
| --- | --- |
| Food | `Tomatoes on toast.`, `The last minute of a soup.` |
| Skincare | `Right after a shower.`, `Under sunscreen.` |
| Yarn | `One hat.`, `Two pairs of mittens.` |
| Plants | `A north window.`, `The end of the hallway.` |

## Facts {#facts}

`custom.facts`. Each fact is a name, a colon and the fact. Only the first colon counts, so `Open: Daily, 9:00 to 5:00` works.

They are shown by a **Product facts** section on the product page, when **Facts** is set to From the product. The product's second image stands beside them, unless you choose another.

| Store | Example, one item to a line |
| --- | --- |
| Food | `Harvested: October 14`, `Keep it: In the dark` |
| Skincare | `Feels like: A clear gel`, `Once open: 12 months` |
| Yarn | `Made of: 100% merino`, `Ball: 100 g, 200 m` |
| Plants | `Light: Low is fine`, `Pets: Keep it away from cats` |

Write only what you know to be true for your product. Ingredients, allergens and warnings are yours to check.

## Color scheme {#color}

`custom.color_scheme`. The number of a color scheme: its place in **Theme settings > Colors**. The first scheme is `1`, the fifth is `5`.

| Store | Example |
| --- | --- |
| Food | `5` for all olive oils |
| Skincare | `4` for everything for dry skin |
| Yarn | `6` for everything for leftovers |
| Plants | `8` for pots and soil |

- **On a product**, it colors the buying column of the product page and the product's card. Cards with colors stand edge to edge in a collection.
- **On a collection**, it colors the top of the collection's page.

Without it, or with a number that doesn't exist, the **Color scheme** of the section is used. If you move a scheme to another place in the theme settings, its number changes, and products with that number take another color.

## The shopping list {#list}

Four metafields on a blog post. [The shopping list](../list/) explains every part of them.

| Store | `custom.list`, one item to a line | `custom.list_products` | `custom.makes` | `custom.time` |
| --- | --- | --- | --- | --- |
| Food | `2 slice(s) \| good bread`<br>`1 tbsp \| *Olive oil \| any good oil` | Olive oil | `2` | `10 minutes` |
| Skincare | `1 pump(s) \| *Gel cleanser`<br>`3 drop(s) \| *Serum` | Gel cleanser, Serum | `1 face(s)` | `5 minutes` |
| Yarn | `+1 ball(s) \| *Merino`<br>`=1 \| *Circular needle` | Merino, Circular needle | `1 hat(s)` | `6 to 10 hours` |
| Plants | `+1 \| *Clay pot`<br>`+½ bag(s) \| *Potting mix` | Clay pot, Potting mix | `1 pot(s)` | `15 minutes` |

## Reviews {#reviews}

`reviews.rating` and `reviews.rating_count` are Shopify's standard review metafields. A review app that supports them fills them in. You don't create them or type in them.

They are shown by the **Rating** block on the product page, and on product cards when **Theme settings > Products > Show rating on product cards** is on. Products without reviews show nothing.

Before you choose an app, ask its developer whether it fills in these two metafields.

## Other details the theme uses

These are standard Shopify fields.

| In the admin | Where it shows |
| --- | --- |
| **Title** | Everywhere. A product's title is shown large on its page, so short names look best. |
| **Description** | On the product page. The first 110 letters are shown in Shop by need. |
| **Type** | Under the name on cards, when Subtitle is empty |
| **Vendor** | The **Product vendor** block, and on cards if you choose it |
| **Collections** | The **Collection link** block shows the first collection the product is in |
| **Compare-at price** | A struck-through price, and the sale badge on cards |
| **Unit price** | Under the price, in the list of variants, and in the cart |
| **SKU** | The **SKU** block |
| **Inventory** | The **Inventory status** block |
| **Variant images** | The image that is shown when a variant is chosen |
| **Swatches** on an option | Color swatches in place of names, and in filters |
| **Alt text** | Read by screen readers |
