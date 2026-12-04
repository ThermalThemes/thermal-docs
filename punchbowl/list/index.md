---
title: "The shopping list"
description: "How to write lists in Punchbowl: the metafields, the format of a line, amounts that grow, Add all, sold-out and unpublished products, and examples for four kinds of store."
---

# The shopping list

A shopping list says what goes into something. Some lines are products from your store, with a price and a checkbox. Others are plain words, for things the customer has or buys elsewhere. Customers uncheck what they already have, choose how much to make, and add the rest to the cart with one button.

The same list is used in four places:

- at the end of a **Scrolling scene**
- in a **Recipe or how-to** section
- on the page of a recipe or how-to
- under **Made with this product** on a product page, when one blog post uses the product

## Two ways to make a list

**On a blog post, with metafields.** Best for anything you want to use in more than one place. Write it once, then pick that blog post in any section. The rest of this page is mostly about this way.

**In the theme editor, with items.** Best for a list you need once. Leave the section's **Blog post** empty, open the **Shopping list** block and add **Shopping list item** blocks. See [Items in the theme editor](#line-blocks).

If the blog post you pick has a list, the items in the theme editor are not used.

## The four metafields {#metafields}

Create these once, for **Blog posts**. [Product data](../product-data/#create-a-definition) shows how.

| Name | Namespace and key | Type | Holds | Example |
| --- | --- | --- | --- | --- |
| List | `custom.list` | Single line text, **List of values** | One line for each item | `2 tbsp \| *Olive oil \| any good oil` |
| List products | `custom.list_products` | Product, **List of values** | The products of the lines marked with `*`, in the same order | Olive oil, Flaky salt |
| Makes | `custom.makes` | Single line text, **One value** | How much it makes | `4` or `1 tray(s)` |
| Time | `custom.time` | Single line text, **One value** | How long it takes | `25 minutes` |

Only `custom.list` is needed.

## How to write a line

A line has up to three parts with a `|` between them. Each item in `custom.list` is one line.

```
amount | name | what to use instead
```

- **Amount**: as you would write it, such as `2 tbsp`, `1½ cups` or `3 slice(s)`.
- **Name**: what it is. Put `*` in front when it is a product you sell.
- **What to use instead**: optional. It is shown under the name after the word "or".

| You write | Customers see |
| --- | --- |
| `2 \| ripe tomato(es)` | 2 ripe tomatoes |
| `1 tbsp \| *Olive oil \| any good oil` | 1 tbsp, then the product's name, its price and a checkbox, with "or any good oil" under it |
| `\| a sharp knife` | a sharp knife, without an amount |

### The marks

| Mark | Where | What it does |
| --- | --- | --- |
| `*` | Before the name | This line sells a product: the next one in `custom.list_products` |
| `*Name: Variant` | The name | Sells that variant of the product, such as `*Face cream: Refill` |
| `=` | Before the amount | The amount stays the same, however much is made |
| `+` | Before the amount | Buys as many as the amount says. Without it, one is bought. |
| `(s)` and `(es)` | In an amount or a plain name | Shown only when the amount is more than one |

### Products: `*` {#products}

The first line with a `*` sells the first product in `custom.list_products`, the second line sells the second, and so on. The number of `*` lines and the number of products must be the same.

Customers see the product's real title. The name you type after the `*` is a note for you. It is shown only if the products can't be matched, so type something customers can read.

### Variants: `*Name: Variant`

For a product with variants, the first available variant is sold. To choose one, write a colon and the variant after the name:

```
1 jar | *Face cream: Refill
+1 ball(s) | *Merino: Undyed
```

The variant can be the variant's title, one of its option values, or its SKU. Capital letters don't matter. For a product with two options, such as size and color, write the variant's full title (`Large / Blue`) or its SKU.

The theme never sells another variant in its place:

- If that variant is sold out, the line says "Sold out".
- If there is no such variant, the line shows "Choose" and links to the product page.

### Amounts that stay the same: `=`

Two hats need two balls of yarn, but one needle.

```
=1 | *Circular needle
=1 pinch | chili flakes
```

### Buying by the piece: `+` {#by-the-piece}

A bottle of oil lasts for many dinners, so a line normally adds one to the cart, however much the customer makes. Use `+` for products that are used up by the piece.

| You write | Making 1 | Making 2 | Making 3 |
| --- | --- | --- | --- |
| `1 tbsp \| *Olive oil` | 1 tbsp, buys 1 | 2 tbsp, buys 1 | 3 tbsp, buys 1 |
| `+1 ball(s) \| *Merino` | 1 ball, buys 1 | 2 balls, buys 2 | 3 balls, buys 3 |
| `+½ bag(s) \| *Potting mix` | ½ bag, buys 1 | 1 bag, buys 1 | 1½ bags, buys 2 |
| `=1 \| *Circular needle` | 1, buys 1 | 1, buys 1 | 1, buys 1 |

Parts are rounded up to a whole piece.

::: warning Only for amounts that count the product
`+250 g` would put 250 in the cart. Use `+` only when the number counts what the customer buys: balls, bags, pots, bulbs.
:::

If your store has less than the amount asks for, the line buys what there is and says so, such as "Only 3 available". Minimum quantities and increments set on the variant are respected.

## How much it makes

`custom.makes` gives the list its minus and plus buttons.

| You write | Customers see | Making twice as much |
| --- | --- | --- |
| `4` | Serves 4 | Serves 8 |
| `1 tray(s)` | 1 tray | 2 trays |
| `1 hat(s)` | 1 hat | 2 hats |
| `1 roast(s), feeds 5` | 1 roast, feeds 5 | 2 roasts, feeds 10 |
| `1 pot(s), 6 inches across` | 1 pot, 6 inches across | 2 pots, 6 inches across |
| `2 jar(s), =8 oz each` | 2 jars, 8 oz each | 4 jars, 8 oz each |

- A number by itself is shown as "Serves 4". That suits food. For everything else, write words: `1 hat(s)`, `1 face(s)`, `1 pot(s)`.
- Start with a number. Without one, the text is shown and there are no buttons.
- The buttons go in steps of one. From four up, an even number goes in steps of two. Customers can make up to four times what you wrote.
- Other numbers in the text grow too, except sizes, times and temperatures. Put `=` before a number that should stay as it is.

### How amounts grow

| You write | Twice as much | What happens |
| --- | --- | --- |
| `1 tbsp` | 2 tbsp | |
| `2 tbsp` | ¼ cup | Teaspoons, tablespoons and cups change to the next unit when that reads better |
| `600 g` | 1.2 kg | So do grams and kilograms |
| `500 ml` | 1 l | And milliliters and liters |
| `1¼ lb` | 2½ lb | |
| `3 drop(s)` | 6 drops | Any other unit stays as typed. Only the number changes. |
| `2-3 tbsp` | 4-6 tbsp | Both ends of a range grow |
| `½ \| lemon(s)` | 1 lemon | |
| `a handful` | a handful | No number, no change |
| `=1 pinch` | 1 pinch | Kept the same |

Write fractions as `½` or `1/2`, and decimals as `1.5` or `1,5`.

Ranges grow at both ends: `2-3 tbsp` becomes 4-6 tbsp, and `2 to 3 cup(s)` becomes 4 to 6 cups. With a `+`, a range buys what its first number says.

## The button

All products are checked at first. The button says what it does and what it costs:

| Checked | The button says |
| --- | --- |
| Everything | Add all 3 to cart, $51 |
| Some | Add 2 to cart, $37 |
| One product, and the list has only one | Add to cart, $14 |
| Nothing | You have it all |

The number counts pieces, so two balls of yarn and one needle are 3. Plain lines are never counted. When the same variant is on two lines, both are added.

After adding, the cart drawer opens. If **Cart type** is **Page**, the customer goes to the cart page.

Under the button the theme shows "Got some already? Uncheck it." You can add your own line in the **Shopping list** block under **Note under the button**.

## When a product can't be bought {#unavailable}

| What happened | What the list does |
| --- | --- |
| The product is sold out | The line says "Sold out" and has no checkbox. The other products can still be added. |
| The variant you named is sold out | The same |
| The product is sold by subscription only | The line shows the price and links to the product page. It has no checkbox. |
| A product in the list is unpublished, archived or deleted | **All** lines of that list become plain text, and the button is gone, until the products match again |

The last row protects your customers. Products are matched to lines by their order. If one is missing, the theme can't be sure which line belongs to which product, so it sells none of them. In the theme editor a note above the list says how many lines and how many products it found.

**To fix it**, publish the product again, or open the blog post and do both of these:

1. Remove the product from `custom.list_products`.
2. Remove the `*` from its line in `custom.list`.

::: tip
A product has to be available on the Online Store sales channel to be in a list. Check this first when a whole list has turned into plain text.
:::

## Examples

### Food: tomatoes on toast

`custom.makes`: `2`. `custom.time`: `10 minutes`.

```
2 slice(s) | good bread
2 | ripe tomato(es)
1 tbsp | *Olive oil | any oil you like the taste of
=1 pinch | *Flaky salt | any salt, a little less of it
```

`custom.list_products`: Olive oil, Flaky salt.

Serving 4 shows 4 slices, 4 tomatoes, 2 tbsp and 1 pinch. One bottle and one tin go into the cart at any size.

### Skincare: an evening routine

`custom.makes`: `1 face(s)`. `custom.time`: `5 minutes`.

```
1 pump(s) | *Gel cleanser | any mild cleanser
1 | clean washcloth(s)
3 drop(s) | *Serum
1 dab(s) | *Face cream: Refill | any plain cream
```

`custom.list_products`: Gel cleanser, Serum, Face cream.

### Yarn: a plain hat

`custom.makes`: `1 hat(s)`. `custom.time`: `6 to 10 hours`.

```
+1 ball(s) | *Merino: Undyed | any medium wool, about 190 yards
=1 | *Circular needle | any US 8 needle, 16 inches long
| a blunt needle and scissors
```

`custom.list_products`: Merino, Circular needle.

Making 3 hats puts three balls and one needle into the cart.

### Plants: potting up a fern

`custom.makes`: `1 pot(s)`. `custom.time`: `15 minutes`.

```
+1 | *Fern
+1 | *Clay pot: 6 inch | anything with a hole in the bottom
+½ bag(s) | *Potting mix | about a quart of any mix
1½ cup(s) | water
```

`custom.list_products`: Fern, Clay pot, Potting mix.

Making 3 pots puts three ferns, three pots and two bags into the cart.

## The Shopping list block

The **Shopping list** block is inside **Scrolling scene**, **Recipe or how-to** and **Recipe or how-to page**. Which blog post the list comes from is a setting of the section.

| Setting | What it does |
| --- | --- |
| **Heading** | The list's title in a Scrolling scene. Leave it empty to use the title of the blog post, or "What you need" without one. The other two show the blog post's own title instead. |
| **Makes** | How much the list makes. Not used when the blog post has its own. |
| **Time** | How long it takes. Not used when the blog post has its own. |
| **Note under the button** | A sentence under the button |

## Items in the theme editor {#line-blocks}

Each **Shopping list item** block is one line.

| Setting | The same as |
| --- | --- |
| **Amount** | The amount. `=` works here too. |
| **Product** | A `*` line and its product |
| **Variant** | The part after the colon. Leave it empty to sell the first one available. |
| **Buy as many as the amount says** | The `+` mark |
| **Name** | The name of something you don't sell |
| **What to use instead** | The third part |

Products are chosen on the item itself here, so one missing product does not affect the others. If a product is unpublished or deleted, its item shows the text in **Name** instead. With an empty **Name**, customers don't see the item.

On the **Recipe or how-to page**, items you add show on every blog post that uses the template and has no list of its own.

## In other languages

The lines in `custom.list` can be translated with Shopify's **Translate & Adapt** app. Keep the `|`, `*`, `=` and `+` marks and the order of the `*` lines. The products are matched by order and not by name, so a translated list sells the same things. If you name a variant, its translated option value or its SKU works. The SKU is the same in every language.
