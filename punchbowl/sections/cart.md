---
title: "Cart"
description: "The cart drawer and the cart page in Punchbowl, the free shipping bar, the order note, and suggestions for what the cart still needs."
---

# Cart

Choose under **Theme settings > Cart > Cart type**:

- **Drawer** (default): the cart slides in from the side after a product is added.
- **Page**: the customer goes to the cart page after adding.

The cart page exists in both cases. The drawer has a "View cart" link to it.

## What both show

- Each product with its image, variant, price, quantity and total, and a link to remove it
- The unit price, the subscription and app details of a product, where there are any
- Discounts on a product or on the whole order
- The free shipping bar, if it is on
- The estimated total, and a line about taxes and shipping
- An order note, which you find on the order in the admin. Turn it off with **Theme settings > Cart > Show order note**.
- The checkout button, and express checkout buttons if your payment settings offer them

Discount codes are entered at checkout.

## Free shipping bar {#free-shipping}

A line that says how much is missing for free shipping, such as "Add $12 more for free shipping." When the amount is reached, it says "Your shipping is free."

1. In the admin, set up free shipping above an amount under **Settings > Shipping and delivery**. The bar only shows a message. It does not change your shipping rates.
2. In the theme editor, go to **Theme settings > Cart** and turn on **Show free shipping bar**.
3. Type the same amount in **Free shipping minimum**, in your store's currency and without a symbol: `50`.

Good to know:

- The bar counts what is left after discounts. Products that aren't shipped, such as gift cards, don't count.
- It shows only to customers who pay in your store's currency.
- It knows one amount for the whole store. If your rates differ by country or by weight, leave it off.

## Cart drawer

The **Cart drawer** section has no settings. It uses the default color scheme. You can add app blocks and Custom Liquid to it.

## Cart page

- **Color scheme**
- Blocks: **Cart suggestion**, app blocks and Custom Liquid

### Cart suggestion {#suggestion}

Suggests a product of a kind that isn't in the cart yet. It stands under the products, in its own color.

| Setting | What to enter |
| --- | --- |
| **Collection** | The kind of product. The first product in stock is suggested, from the first eight of the collection. |
| **Heading** | What the cart still needs |
| **Color scheme** | The color you use for this kind of product |

It is shown while nothing in the cart comes from that collection. Two suggestions show at most. If you add more blocks, the first two that apply are shown. To see one in the theme editor, add a product to your cart first.

| Store | Heading | Collection |
| --- | --- | --- |
| Food | Salt? | Salt and spice |
| Skincare | It's sunny out | Sunscreen |
| Yarn | Got a needle? | Needles |
| Plants | No pot? | Pots |

This block is on the cart page only, not in the drawer.

## Empty cart

An empty cart shows four products from your catalog and a button. **Empty cart link** in the theme settings decides where the button leads.

## Not included

The theme has no gift wrapping. Apps can add it.
