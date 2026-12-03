---
title: "FAQ"
description: "Answers to common questions about Punchbowl: pictures, the build-up, lists, colors, fonts, the cart, filters, languages and updates."
---

# FAQ

## Starting

### Do the demo store's products and pictures come with the theme?

No. The theme comes with its settings, pages and sections. The demo stores show what it can look like with products, photos and text in it.

### I don't sell food. Can I use it?

Yes. Three of the four presets are for skincare, yarn and plants. Some settings say "Recipe" or "Taste words", but customers only see what you write. See [Recipe and how-to pages](../recipes/#steps) for changing the heading "Method".

### Can I change to another preset later?

You can change every color, font and shape in the theme settings. See [Changing to another look](../presets/#changing-to-another-look).

### My home page shows gray placeholders.

Those sections have no product, picture or blog chosen yet. Choose them, or remove the section. Customers can see placeholders too.

## Pictures

### Do I need pictures with a transparent background?

No. Every section works with ordinary photos. Transparent pictures stand free on the page and can fall or pour in the build-up. See [Pictures](../pictures/).

### My products are in white boxes.

Your files are .png or .webp with a white background. Set **Theme settings > Products > Product pictures** to **Photo**, or remove the background.

### My products have the wrong size beside each other.

Fill in `custom.pack_height` with the height of the whole picture in real life, shadow included. Trim the empty space around the product first. See [Real size](../pictures/#real-size).

### Pictures look blurry.

The file you uploaded is too small. See [Sizes to upload](../pictures/#image-sizes).

## The build-up

### Does it work with one photo?

Yes. The products and words move and the photo stays. See [With one photo](../build-up/#with-one-photo).

### The loose pieces fade in instead of falling.

They touch each other, there are more than 140, or one is very large. See [Loose pieces](../build-up/#loose-pieces).

### Nothing moves on my computer.

Check whether your device is set to reduce motion. The theme then shows a still page. It does the same on phones held sideways.

### Can I have more than four steps?

No. A fifth Step block is not shown.

## Lists

### My whole list turned into plain text.

The number of lines marked with `*` and the number of products that customers can see are no longer the same. Usually one product was unpublished. See [When a product can't be bought](../list/#unavailable).

### My blog post doesn't show its list.

Choose **recipe** under **Theme template** on the blog post. Then check that the metafield is exactly `custom.list` and a list of single line text.

### The cart gets one ball of yarn, but the pattern needs three.

Put `+` in front of the amount, as in `+3 ball(s)`. See [Buying by the piece](../list/#by-the-piece).

### It says "Serves 1" for a hat.

Write words in `custom.serves`, such as `1 hat(s)`. A number by itself is shown as "Serves".

### Can a list have products in a certain size?

Yes. Write the version after a colon, as in `*Face cream: Refill`.

### Are the recipes' amounts converted between cups and grams?

No. Amounts only change within a system, for example from tablespoons to cups or from grams to kilograms.

## Colors and fonts

### How do I give a product its own color?

Enter a scheme's id, such as `scheme-5`, in its `custom.color_scheme` metafield. See [A color of its own](../product-data/#color).

### How do I change the color of the Sale label?

It uses the **Accent** of the color scheme it stands on. Change the accent there.

### Can I upload my own font?

Not with a setting. You can choose any font in Shopify's font library. See [Typography](../customizing/typography).

### Why are some headings smaller than others?

Headings are as large as their words allow. Shorten the heading or its longest word. See [Headings that fit themselves](../customizing/typography#fit).

## Cart and products

### How do I turn off the cart drawer?

Set **Theme settings > Cart > Cart type** to **Page**.

### Why does a card say "Choose" and not "Add"?

The product has two or more options, or is sold by subscription only. The customer has to choose on the product page.

### Do subscriptions, gift cards and B2B prices work?

The product page shows subscription choices from subscription apps, the recipient form for gift cards, quantity rules and volume pricing. Products sold by subscription only can't be bought from a list. The list links to their page.

### Can I show reviews?

Reviews come from an app. Add the app's block to the product page.

## Filters and search

### I don't see any filters.

Filters are made in Shopify's **Search & Discovery** app. See [Filters](../sections/collection#filters).

## Languages

### Which languages are included?

English, German, Spanish, French and Italian, for the theme's own words. See [Translations](../customizing/translations).

### Can I change "Add to cart" or "Got some already? Untick it."?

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
