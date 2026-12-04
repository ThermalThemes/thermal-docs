---
title: "Cart"
description: "The cart drawer and the cart page in Mammoth: how to choose between them and what each shows."
---

# Cart

Customers can review their cart in a drawer that slides in from the side, or on a separate cart page. Choose under **Theme settings > Cart > Cart type**.

- **Drawer** (default). Adding a product opens the drawer. Customers can keep shopping without leaving the page.
- **Page**. The cart link in the header goes to the cart page, and so does adding a product on its product page.

The cart page always exists, whichever you choose. The drawer has a **View cart** link to it.

## What each product in the cart shows

In both the drawer and the page:

- The product image, name and chosen options, and its line of facts if it has one ([Spec metafield](../product-data/#custom-spec)).
- Any extra details, such as a subscription plan or personalization from an app.
- The unit price for products sold by measure.
- Discounts on that product.
- The quantity, with plus and minus buttons, and a remove link.
- The total for that product, with the original price struck through when a discount lowered it.

Under the products: the subtotal and any discounts on the whole order, the estimated total, and a note about taxes and shipping.

If Shopify refuses a change, for example because there is not enough stock, a message says so.

Customers can also use the **express checkout buttons** your payment settings offer, such as Shop Pay, Apple Pay and Google Pay.

## Settings for both

These are under **Theme settings > Cart**.

- **Show order note**. On by default. Customers can leave a note, which you see on the order in your Shopify admin.
- **Show free shipping bar**. Off by default. Tells customers how much more to add for free shipping.
- **Free shipping minimum**. Type the amount in your store's currency, without a symbol. The bar shows this amount and does not change your shipping rates, so match the two. It counts the total after discounts, without products that are not shipped. The bar shows only to customers who pay in your store's currency.
- **Empty cart link**. Where the button in an empty cart leads. Your full catalog is used when it is empty.

An empty cart also shows up to four products from your store.

## Cart drawer

The cart drawer has no settings of its own. It uses the **Default color scheme** from theme settings.

To add an app block or a Custom Liquid block, for example for shipping protection, open the **Cart drawer** section in the **Overlays** group of the theme editor.

## Cart page

- **Color scheme**. Default: Scheme 1.

You can add app blocks and Custom Liquid blocks to it. The cart page works even if a customer's browser has JavaScript turned off.

## Discounts

Discount codes are entered at checkout. Automatic discounts, and codes already applied, show in the cart: on the product they apply to, or in the totals for discounts on the whole order.

## Tips

- If you rely on an app that adds fields to the cart (gift messages, delivery dates), check whether it supports the drawer, the page, or both, and set **Cart type** to match.
- The words about taxes and shipping under the total follow your store's tax settings.

## Not included

Mammoth does not include a gift wrapping option. Apps can add one. For a bar that keeps Add to cart in view on the product page, see [Buying](../customizing/#buying).
