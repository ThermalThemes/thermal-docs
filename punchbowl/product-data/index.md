---
title: "Product data"
description: "Every metafield Punchbowl reads, for products, collections and blog posts: namespace and key, type, an example, what it adds, and how to create it in the Shopify admin."
---

# Product data

Punchbowl works with ordinary Shopify products. It can also read a few metafields. All of them are optional, and where one is empty, that part is left out.

## All metafields

### Products

| Namespace and key | Type | Example | What it adds |
| --- | --- | --- | --- |
| `custom.subtitle` | Single line text | `finishing oil` | One line under the name on product cards |
| `custom.pack_height` | Dimension | `21 cm` | The real height of the whole picture. See [Pictures](../pictures/#real-size). |
| `custom.pack_width` | Dimension | `18 cm` | The real width of the whole picture. Used instead of the height when both are filled in. |
| `custom.taste` | Single line text, **List of values** | `Peppery`, `Heat 3/5` | [Taste words](#taste) on the product page |
| `custom.uses` | Single line text, **List of values** | `Tomatoes on toast.` | [Uses](#uses) in large type |
| `custom.facts` | Single line text, **List of values** | `Made in: Oregon` | [Facts](#facts) beside a picture |
| `custom.color_scheme` | Single line text | `scheme-5` | The product's [own color](#color) |

### Collections

| Namespace and key | Type | Example | What it adds |
| --- | --- | --- | --- |
| `custom.color_scheme` | Single line text | `scheme-5` | The color of the top of the collection's page |

### Blog posts

| Namespace and key | Type | Example | What it adds |
| --- | --- | --- | --- |
| `custom.list` | Single line text, **List of values** | `1 tbsp \| *Olive oil \| any good oil` | The list. See [The list](../list/). |
| `custom.list_products` | Product, **List of values** | Olive oil, Flaky salt | The products of the lines marked with `*`, in the same order |
| `custom.serves` | Single line text | `4` or `1 hat(s)` | How much it makes |
| `custom.time` | Single line text | `25 minutes` | How long it takes |

## Create a metafield definition {#create-a-definition}

You do this once for each metafield. The steps below create `custom.facts`.

1. In the Shopify admin, go to **Settings > Metafields and metaobjects**.
2. Click **Products**. For the other tables on this page, click **Collections** or **Blog posts**.
3. Click **Add definition**.
4. In **Name**, enter a name for yourself, such as `Facts`.
5. Check **Namespace and key**. It must be exactly `custom.facts`. Shopify makes it from the name, so correct it if it differs.
6. Click **Select type** and choose the type from the table, here **Single line text**.
7. If the table says **List of values**, click **One value** and change it to **List of values**.
8. Leave the validation rules empty.
9. Click **Save**.

::: warning The key has to match
The theme looks for the namespace and key, not for the name. `custom.fact` or `custom.Facts` is not found. Check **List of values** before you save as well: changing the type later can mean starting again with a new definition.
:::

## Fill in the values

1. Open a product, collection or blog post in the admin.
2. Scroll to **Metafields**.
3. Click the metafield and enter the value. In a list, each line is an item of its own. Click **Add item** for the next one.
4. Save.

To fill in many products at once, use Shopify's bulk editor or a CSV import.

## Taste words {#taste}

`custom.taste` is a few words about what the product is like. They are shown by the **Taste words** block on the product page.

An entry that ends in a score out of five, such as `Heat 3/5`, is drawn as the word and five dots, three of them filled. Write a space before the score and a whole number from 0 to 5.

The words don't have to be about taste:

| Store | Values |
| --- | --- |
| Food | `Grassy`, `Peppery`, `Heat 2/5` |
| Skincare | `Thick`, `No scent`, `Richness 4/5` |
| Yarn | `Soft`, `Springy`, `Thickness 3/5` |
| Plants | `Trailing`, `Light 2/5`, `Water 3/5` |

## Uses {#uses}

`custom.uses` is a list of what the product is good for. Write short lines, because they are shown very large.

They are used in two places:

- a **Large text list** section on the product page, when **Source** is Product. It shows up to five lines.
- a **Shop by question** section with one product. It shows the first three.

| Store | Values |
| --- | --- |
| Food | `Tomatoes on toast.`, `The last minute of a soup.` |
| Skincare | `Right after a shower.`, `Under sunscreen.` |
| Yarn | `One hat.`, `Two pairs of mittens.` |
| Plants | `A north window.`, `The end of the hallway.` |

## Facts {#facts}

`custom.facts` is a list of facts, each written as a name, a colon and the fact:

```
Harvested: October 14
Made in: Corvallis, Oregon
Keep it: In the dark, and use it within a year
```

Only the first colon counts, so `Open: Daily, 9:00 to 5:00` works.

They are shown by a **Product facts** section on the product page when **Source** is Product. The product's second picture stands beside them, unless you choose another.

| Store | Values |
| --- | --- |
| Food | `Ingredients: …`, `Allergens: …`, `Keep it: …` |
| Skincare | `Ingredients: …`, `Left out: …`, `Once open: …` |
| Yarn | `Made of: …`, `Ball: 100 g, 200 m`, `Gauge: …` |
| Plants | `Light: …`, `Water: …`, `Pets: …` |

## A color of its own {#color}

`custom.color_scheme` holds the id of one of the theme's color schemes: `scheme-1` to `scheme-8`, in lower case and with a hyphen. Scheme 5 in the theme editor is `scheme-5`.

- **On a product**, it colors the buying column of the product page and the product's card. Cards with colors stand edge to edge in a collection.
- **On a collection**, it colors the top of the collection's page.

Without it, the **Color scheme** of the section is used. If you change the colors of a scheme, everything on it follows.

::: tip
If you type a scheme that doesn't exist, the product keeps no color of its own and may show the wrong ones. If colors look wrong, check the spelling first.
:::

## Other details the theme uses

These are standard Shopify fields.

| In the admin | Where it shows |
| --- | --- |
| **Title** | Everywhere. A product's title is shown large on its page, so short names look best. |
| **Description** | On the product page. The first 110 letters are shown in Shop by question. |
| **Type** | Under the name on cards, when `custom.subtitle` is empty |
| **Vendor** | The **Product vendor** block |
| **Collections** | The **Collection link** block shows the first collection the product is in |
| **Compare-at price** | A struck-through price, and a Sale label on cards |
| **Unit price** | Under the price, in the list of sizes, and in the cart |
| **Variant images** | The picture that is shown when a version is chosen |
| **Swatches** on an option | Color dots in place of names, and in filters |
| **Alt text** | Read by screen readers |
