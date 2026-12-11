---
title: "FAQ"
description: "Answers to common questions about Mammoth: images, colors, fonts, the cart, filters, languages and more."
---

# FAQ

## Images

### Do I need cut-out images to use Mammoth?

No. Mammoth works with any product images. Images with a transparent background stand on the line; other images are shown whole, with their bottom edge on the same line. The theme looks most distinctive with cut-outs, so consider making them for at least your Hero product and best sellers. See [The Shelf and product images](../shelf/).

### Why does my product not stand on the line?

The image is a .jpg, or a .png without a transparent background. Only the product in an image with real transparency can stand on the line. Export the image again as a .png with the background removed, and upload it as the product's first image. Also check **Theme settings > Product display > Image style**: it should be **Cut-outs on a line**.

### My cut-out looks small on the page. How do I make it bigger?

Trim the empty space around the product in the image file. Leave only a few pixels around it.

### My product seems to float above the line, or sink below it.

The theme rests the lowest solid part of the product on the line. Very faint shadows are ignored, but a strong shadow, a reflection or stray pixels below the product are treated as its base. Clean the bottom edge of the file and upload it again.

### What size should product images be?

At least 1600px on the longest side; 2000px is better. See [Image sizes](../shelf/#image-sizes) for every section.

### Images look blurry on the product page.

The uploaded file is too small. Shopify never enlarges an image beyond its original size. Upload a larger original.

### Can customers see product images larger?

Yes. **Enlarge** on the product page opens the images at a larger size. Upload large, sharp images, and use the [Close-up images](../sections/signature#close-up-images) section for details.

### Can I show only the images of the chosen color?

Yes. On the product page, click the **Images** block and turn on **Show only the chosen variant's images**. Each variant needs an image of its own. Images that belong to no variant always show.

### How do I make all product cards the same size?

Set **Theme settings > Product display > Image style** to **Cropped to 4:5**. Product showcase and Tabbed collections have an **Image style** of their own.

## Colors and fonts

### How do I change the accent color?

The accent is set in each of the seven color schemes, and Scheme 7 uses it as a background. Change them together. See [Changing the accent color](../customizing/color#changing-the-accent-color).

### How do I change the background of a section?

Click the section and change its **Color scheme**, the last setting. The scheme you pick is the one you see.

### How do I make my store dark?

Pick a dark **Color scheme** in each section, and set **Theme settings > Colors > Default color scheme** to a dark one, such as Scheme 3. The default is used for the cart drawer and ordinary pages. See [Making the store darker or lighter](../customizing/color#making-the-store-darker-or-lighter).

### Can I use my own font?

Mammoth uses Shopify's font library, chosen under **Theme settings > Typography**. Using a font that is not in the library requires code changes, which are outside theme support.

### My headings look too heavy or too tight after changing the font.

Change **Theme settings > Heading proportions, accent and motion > Heading proportions** to match the kind of heading font you chose: **For serif fonts**, **For bold sans serif fonts** or **For sans serif fonts**.

### How do I turn off the animations?

Set **Theme settings > Heading proportions, accent and motion > Animations** to **Off**.

## Sections and layout

### Where is the layout option for a section?

Click the section itself. **Layout** is the first setting of most of Mammoth's own sections. If you see an image or product setting instead, you have clicked a block inside the section.

### Why can I not find a setting that is in this documentation?

Settings that your layout does not use are hidden. For example, **Media position** shows in the Video section only when **Layout** is **Beside the text**.

### How do I change the space between sections?

**Theme settings > Layout > Section spacing**: **Compact**, **Standard** or **Generous**. It applies to every section. Neighboring sections that share a color scheme sit closer together.

### Why is the header not transparent over my first section?

The first section must be a **Hero**, and it must be as dark or as light as the **Overlay color scheme** in theme settings. Also check that the Header's **Transparent header** is not set to **Never**. See [The header over a Hero](../customizing/color#the-header-over-a-hero).

### How do I add an image to the menu?

Add an **Image in the menu** block to the Header and type the name of the menu item it belongs to. See [Image in the menu](../sections/header-footer#image-in-the-menu). Links to collections can show the collection's image by themselves: see [Menus](../sections/header-footer#menus).

### Why do my social media links not show?

Add the full addresses under **Theme settings > Social media**. They show in the Footer with large closing section. In the Footer section, they show in the **Brand** block when its **Information shown** is **With text and social media icons**.

### How do I remove "Powered by Shopify"?

Click the footer section and turn off **Show Powered by Shopify**.

## Products, collections and cart

### How do I add filters to collection pages?

Filters are set up in Shopify's **Search & Discovery** app, not in the theme. Once added there, they show automatically. See [Filtering](../sections/collection#filtering).

### How do I change how many products a collection page shows?

In the **Collection products** section, set **Products per page** to 12, 24, 36 or 48, and **Products per row** to 3, 4 or 5.

### How do I show color swatches?

In the Shopify admin, open a product, edit its color option, and assign a swatch (a color or an image) to each value. Swatches then show on product cards, and in the variant picker when its **Style** is **Buttons**.

### How do I add a "New" badge to a product?

Create a product metafield `custom.badge` (single line text) and type New on the product. Make sure the **Badges** block is on your product page. See [Product data](../product-data/#custom-badge).

### How do I show a line of facts under product names?

Create a product metafield `custom.spec` (single line text) and fill it in, for example "Stoneware · 1.2 L". See [Product data](../product-data/#custom-spec).

### How do I show the vendor on product cards?

Turn on **Theme settings > Product display > Show vendor**.

### Can I use a cart page instead of the drawer?

Yes. Set **Theme settings > Cart > Cart type** to **Page**.

### Can I show how much is left for free shipping?

Yes. Turn on **Theme settings > Cart > Show free shipping bar** and fill in the **Free shipping minimum**. See [Cart](../sections/cart#settings-for-both).

### Does Mammoth have quick view or quick add?

There is no quick view. Product cards have an **Add** button, on by default: **Theme settings > Buying > Show an add button on product cards**. A product with options to choose, such as a size, shows **Choose** instead and opens its page. Customers can also add products in the Hero, Numbers, Product with details and Shop the set sections, and in the Complementary products block on the product page.

### Does Mammoth support subscriptions, pickup and gift cards?

Yes. Subscription options show in the Buy buttons block when a product has selling plans. The Pickup availability block shows local pickup. Gift card products show a form to send the card to someone.

### Does Mammoth show product reviews?

The **Rating** block shows the average rating and the number of reviews from Shopify's standard review metafields, which review apps fill in. The reviews themselves are shown by your review app's own app block, which you add to the product page.

### Can I ask for more in the contact form?

Yes. Add a **Text field** or **Dropdown** block to the Contact form section. See [Contact form](../sections/standard#contact-form).

## Languages, updates and code

### Which languages is the theme translated into?

English, German, Spanish, French and Italian. You can edit any wording, and translate into other languages. See [Translations and languages](../customizing/translations).

### How do I update the theme?

When an update is available, a notice appears on the theme in **Online Store > Themes**. Shopify adds the updated version to your library as a new copy and carries your theme editor settings across. Review the copy, then publish it. Changes made in the code editor are not carried across.

### Can I edit the theme's code?

You can, under **Online Store > Themes > Edit code**. Always duplicate the theme first so you have a copy to return to. Code changes are not covered by theme support, and they are not carried over when the theme updates. For custom work, consider hiring a Shopify Partner.

### Can I use Mammoth on more than one store?

A theme license covers one store. Each store needs its own purchase.

### Something is not listed here.

[Contact support](../contact/). We are glad to help.
