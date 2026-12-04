---
title: "FAQ"
description: "Answers to common questions about Punchbowl: images, the scrolling scene, lists, colors, fonts, the cart, filters, languages and updates."
---

# FAQ

## Starting

### Do the demo store's products and images come with the theme?

No. The theme comes with its settings, pages and sections. The demo stores show what it can look like with products, photos and text in it.

### I don't sell food. Can I use it?

Yes. Three of the four presets are for skincare, yarn and plants. The same sections show a routine, a pattern or a how-to. Customers only see the words you write. See [Recipes and how-tos](../recipes-and-how-tos/).

### Can I change to another preset later?

You can change every color, font and shape in the theme settings. See [Changing to another look](../presets/#changing-to-another-look).

### My home page shows gray placeholders.

Those sections have no product, image or blog chosen yet. Choose them, or remove the section. Customers can see placeholders too.

## Images

### Do I need images with a transparent background?

No. Every section works with ordinary photos. Transparent images stand free on the page and can fall or pour in the scrolling scene. See [Images](../pictures/).

### My products are in white boxes.

Your files are .png or .webp with a white background. Set **Theme settings > Products > Product images** to **Photos**, or remove the background.

### My products have the wrong size beside each other.

Fill in `custom.pack_height` with the height of the whole image in real life, shadow included. Trim the empty space around the product first. See [Real size](../pictures/#real-size).

### Can product photos be portrait?

Yes. Set **Theme settings > Products > Photo shape** to Portrait (4:5), or to Original to leave each photo as it is.

### Can customers zoom in?

Yes. Open a product in the theme editor, click the **Product media** block and turn on **Let customers enlarge images**.

### Images look blurry.

The file you uploaded is too small. See [Sizes to upload](../pictures/#image-sizes).

## The scrolling scene

### Does it work with one photo?

Yes. The products and words move and the photo stays. See [With one photo](../scrolling-scene/#with-one-photo).

### The loose pieces fade in instead of falling.

They touch each other, there are more than 140, or one is very large. See [Loose pieces](../scrolling-scene/#loose-pieces).

### Nothing moves on my computer.

Check whether your device is set to reduce motion. The theme then shows a still page. It does the same on phones held sideways.

### Can I have more than four steps?

No. A fifth Step block is not shown.

## Shopping lists

### My whole list turned into plain text.

The number of lines marked with `*` and the number of products that customers can see are no longer the same. Usually one product was unpublished. The theme editor shows both numbers above the list. See [When a product can't be bought](../list/#unavailable).

### My blog post doesn't show its list.

Choose **shopping-list** under **Theme template** on the blog post. Then check that the metafield is exactly `custom.list` and a list of single line text.

### The cart gets one ball of yarn, but the pattern needs three.

Put `+` in front of the amount, as in `+3 ball(s)`. See [Buying by the piece](../list/#by-the-piece).

### It says "Serves 1" for a hat.

Write words in `custom.makes`, such as `1 hat(s)`. A number by itself is shown as "Serves".

### Can a list have products in a certain size?

Yes. Write the variant after a colon, as in `*Face cream: Refill`.

### Are amounts converted between cups and grams?

No. Amounts only change within a system, for example from tablespoons to cups or from grams to kilograms.

## Colors and fonts

### How do I give a product its own color?

Type the number of a scheme, such as `5`, in its Color scheme metafield (`custom.color_scheme`). See [Color scheme](../product-data/#color).

### How do I change the color of the sale badge?

Change **Sale** and **Text on sale** in **Theme settings > Colors**.

### Can I upload my own font?

Not with a setting. You can choose any font in Shopify's font library. See [Typography](../customizing/typography).

### Why are some headings smaller than others?

Headings are as large as their words allow. Shorten the heading or its longest word. To make all of them smaller, set **Theme settings > Headings and shapes > Heading size** to Small. See [Headings that fit themselves](../customizing/typography#fit).

## Cart and products

### How do I turn off the cart drawer?

Set **Theme settings > Cart > Cart type** to **Page**.

### Why does a card say "Choose" and not "Add"?

The button adds a product only when there is little to choose: one variant, or two or three sizes at different prices. For everything else, and for products sold by subscription only, the customer chooses on the product page.

### Do subscriptions, gift cards and B2B prices work?

The product page shows subscription choices from subscription apps, the recipient form for gift cards, quantity rules and volume pricing. Products sold by subscription only can't be bought from a list. The list links to their page.

### Can I show reviews?

Reviews come from a review app. If the app fills in Shopify's standard review metafields, the **Rating** block shows the stars on the product page, and **Show rating on product cards** shows them on cards. See [Reviews](../product-data/#reviews). For the reviews themselves, add the app's block to the product page.

### Can I show how many are left?

Yes. Add the **Inventory status** block to the product page. See [Inventory status](../sections/product-page#inventory).

### Can I show a "New" label on a product?

Yes. Type it in the product's Badge metafield (`custom.badge`). See [Badge](../product-data/#badge).

### The free shipping bar doesn't show.

Turn on **Theme settings > Cart > Show free shipping bar** and check **Free shipping minimum**. The bar shows only when the cart has something to ship, and only to customers who pay in your store's currency.

## Filters and search

### I don't see any filters.

Filters are made in Shopify's **Search & Discovery** app. See [Filters](../sections/collection#filters).

## Languages

### Which languages are included?

English, German, Spanish, French and Italian, for the theme's own words. See [Translations](../customizing/translations).

### Can I change "Add to cart" or "Got some already? Uncheck it."?

Yes, with **Edit default theme content**. See [Change the theme's words](../customizing/translations#change-the-themes-words).

## Updates and code

### How do I get updates?

Updates are free. When one is available, Shopify shows it in your theme library. The [changelog](../changelog/) says what changed.

### Can I edit the code?

Yes, at your own risk. Duplicate the theme first. Put your own styles in `assets/custom.css` and your own scripts in `assets/custom.js`. Changes to other files can keep you from updating easily, and theme support does not cover them.

### Something looks wrong after I installed an app.

Turn the app off for a moment. If the problem goes away, contact the app's developer.

### My question isn't here.

[Contact us](../contact/).
