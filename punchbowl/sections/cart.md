---
title: "Cart"
description: "The cart drawer and the cart page in Punchbowl, and how to offer customers what their cart is missing."
---

# Cart

Choose under **Theme settings > Cart > Cart type**:

- **Drawer** (default): the cart slides in from the side after a product is added.
- **Page**: the customer goes to the cart page after adding.

The cart page exists in both cases. The drawer has a "View cart" link to it.

## What both show

- Each product with its picture, version, price, quantity and total, and a link to remove it
- The unit price, the subscription and app details of a product, where there are any
- Discounts on a product or on the whole order
- The estimated total, and a line about taxes and shipping
- An order note, which you find on the order in the admin
- The checkout button, and express checkout buttons if your payment settings offer them

Discount codes are entered at checkout.

## Cart drawer

The **Cart drawer** section has no settings. It uses the default color scheme. You can add app blocks and Custom Liquid to it.

## Cart page

- **Color scheme**
- Blocks: **What the cart is missing**, app blocks and Custom Liquid

### What the cart is missing {#missing}

Offers a product of a kind that isn't in the cart yet. It stands under the products, in the color of its question.

| Setting | What to enter |
| --- | --- |
| **Collection** | The kind of product. The first available product of the collection is offered. |
| **What is wrong** | The same words as in the question |
| **Color scheme** | The same color as the question |

It is shown while nothing in the cart comes from that collection. Add one block for each kind of product you sell. The first two that apply are shown.

| Store | What is wrong | Collection |
| --- | --- | --- |
| Food | It's flat. | Salt and spice |
| Skincare | It's sunny out. | Sunscreen |
| Yarn | No needles? | Needles |
| Plants | No pot? | Pots |

This block is on the cart page only, not in the drawer.

## Empty cart

An empty cart shows four products from your catalog and a button. **Empty cart link** in the theme settings decides where the button leads.

## Not included

The theme has no gift wrapping and no bar for free shipping. Apps can add these.
