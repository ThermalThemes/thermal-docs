---
title: "Standard sections"
description: "Reference for Mammoth's general-purpose sections and the sections of the blog, blog post, page, collections list, password and page not found pages."
---

# Standard sections

General-purpose sections for building any page. Settings are listed in the order you see them in the theme editor.

**In every section here:**

- **Color scheme** is the last setting, and starts with Scheme 1. It is not repeated below. See [Color schemes](../customizing/color).
- Most sections begin with a fixed **Section header** block. It has an **Alignment** (**Left** or **Center**) and holds **Subheading**, **Heading**, **Text** and **Button** blocks.
- Unless noted, you can also add the [shared blocks](./#shared-blocks) and blocks from your apps.

## Accordion

Questions and answers, or any content that opens and closes row by row. Use it for shipping and returns, or care instructions.

- **Width**. **Narrow** (default) or **Page**.
- **Keep one row open at a time**. Off by default.

**Row** blocks: **Heading**, **Text**, and **Open by default**.

## Blog posts

The newest posts from one blog.

- **Blog**.
- **Posts per row**. **3** (default), **4** or **5**. On large screens. The section shows this many posts.
- **Mobile layout**. **Stack** (default), **Two columns** or **Swipe**.
- **Image shape**. **Original**, **Square (1:1)**, **Portrait (4:5)**, **Landscape (3:2)** (default) or **Wide (16:9)**.
- **Information shown**. **Heading and image**, **With excerpt** (default) or **With author**. With excerpt also shows the first tag, and the reading time of posts of two minutes or more. With author adds the author to that.

Dates show in all three. To hide dates or authors everywhere, use **Theme settings > Blog posts**.

## Collection list

Tiles that link to collections or to any page.

- **Layout**. **Grid** (default) or **Carousel**.
- **Collections per row**. **3**, **4** (default) or **5**. On large screens. Smaller screens show fewer.
- **Mobile layout**. **Two columns** (default), **Stack** or **Swipe**. Shown with **Grid**.
- **Image shape**. **Original**, **Square (1:1)** (default), **Portrait (4:5)**, **Landscape (3:2)** or **Wide (16:9)**.

**Collection** blocks:

- **Collection**.
- **Image**. Replaces the collection's own image. 2000 x 2000px .jpg recommended.
- **Heading**. Replaces the collection's title.
- **Text**.
- **Tile size**. **Standard** (default), **Wide**, **Tall** or **Feature**. Wide takes two columns, Tall two rows, and Feature two of each. For the grid, on tablets and larger screens.

**Link tile** blocks: **Heading**, **Text**, **Link**, **Tile size** and **Color scheme** (default: Scheme 3). Use one for "Shop all".

## Contact form

A form that sends you an email.

- **Width**. **Narrow** (default) or **Page**.
- **Alignment**. **Left** (default) or **Center**.
- **Information shown**. **Name, email, message**, **With phone** (default) or **With phone and subject**.

To ask for anything else, add a block. Its field shows above the message.

- **Text field**: **Name**, **Show as a large box** and **Required**.
- **Dropdown**: **Name**, **Choices** (separate them with commas) and **Required**.

The name is shown above the field, and before the answer in the email you get. Give each field its own name.

Messages go to the sender email set in **Settings > Notifications** in your Shopify admin. This section also accepts app blocks and Custom Liquid blocks, but not the other shared blocks.

## Custom Liquid

A place for an app snippet or your own code.

- **Liquid code**.

This section takes no blocks.

## Featured collection

Products from one collection in a grid or carousel. For one large product or more layouts, see [Product showcase](./signature#product-showcase).

- **Collection**.
- **Layout**. **Grid** (default) or **Carousel**.
- **Products per row**. **3**, **4** (default) or **5**. On large screens. Smaller screens show fewer.
- **Rows**. **1**, **2** (default) or **3**. Shown with **Grid**.
- **Mobile layout**. **Two columns** (default), **Stack** or **Swipe**. Shown with **Grid**.

Images follow **Theme settings > Product display > Image style**.

## Featured product

One product with its images and buy buttons, on any page.

- **Product**.
- **Width**. **Page** (default) or **Wide**.
- **Media position**. **Left** (default) or **Right**.
- **Column widths**. **Equal** (default), **Wider media** or **Wider text**.

**Images** (fixed block) works as on the [product page](./product-page#images).

**Product information** (fixed block) holds these blocks: Product vendor, Product title, Product price, Variant picker, Quantity selector, Volume pricing, Buy buttons, Pickup availability, Description, Text, Collapsible row, Custom Liquid and app blocks. They work as on the [product page](./product-page).

## Icon list

A row of short promises, each with an icon: delivery, returns, guarantee.

- **Items per row**. **3**, **4** (default) or **5**. On large screens. Smaller screens show fewer.
- **Mobile layout**. **Stack** (default) or **Two columns**.
- **Alignment**. **Left** (default) or **Center**.

**Icon item** blocks: **Icon** (Shield, Wrench, Delivery truck, Return arrow, Parcel, Card, Lock, Speech bubble, Leaf, Globe, Mountain, Water drop, Gift, Recycle, Clock or Star), **Heading** and **Text**.

## Media grid

Image and text tiles of different sizes.

- **Width**. **Page**, **Wide** or **Full** (default). Full runs the tiles edge to edge with no gaps between them. Page and Wide keep the page margins and a gap.

**Tile** blocks:

- **Image**. 2000 x 2000px .jpg recommended. Leave it empty for a tile with text only.
- **Heading**, **Text** and **Link**.
- **Tile size**. **Standard** (default) fills one cell, **Wide** two side by side, **Tall** two stacked, **Feature** four. On phones a tile with text takes the full row.
- **Color scheme**. Colors the tile when it has no image, and the band behind text over an image.

## Media with text

An image or video beside text.

- **Width**. **Page** (default), **Wide** or **Full**. Full runs the image or video to the edge of the screen.
- **Column widths**. **Equal**, **Wider media** (default), **Mostly media** or **Wider text**.
- **Media position**. **Left** (default) or **Right**.
- **Image shape**. **Original**, **Square (1:1)**, **Portrait (4:5)** (default), **Landscape (3:2)** or **Wide (16:9)**.

**Media** (fixed block): **Image** (1800 x 2250px .jpg recommended) and **Video**. A video plays without sound and on a loop while it is on screen, with a pause button. The image, or the video's own cover when there is no image, shows until it plays, and for visitors who ask for reduced motion.

## Multi-column

Columns with an image or icon, a heading and text.

- **Columns per row**. **3** (default), **4** or **5**. On large screens. Smaller screens show fewer.
- **Image shape**. **Original**, **Square (1:1)**, **Portrait (4:5)**, **Landscape (3:2)** (default) or **Wide (16:9)**.
- **Mobile layout**. **Stack** (default) or **Two columns**.

**Column** blocks: **Image** (1200 x 800px .jpg recommended), **Icon** (shown when there is no image), **Heading**, **Text** and **Link**. A link needs a heading.

## Newsletter

An email signup.

- **Width**. **Narrow**, **Page** (default) or **Wide**. Narrow stacks the signup under the text. Page and Wide set it beside the text on larger screens.

Subscribers are added to **Customers** in your Shopify admin.

## Process steps

Numbered steps: how something is made, how ordering works.

- **Steps per row**. **3** (default), **4** or **5**. On large screens. Steps are numbered in the order you arrange them.
- **Mobile layout**. **Stack** (default) or **Two columns**.
- **Alignment**. **Left** (default) or **Center**.

**Step** blocks: **Image** (1600 x 900px .jpg recommended), **Image shape** (default: **Wide (16:9)**), **Heading** and **Text**.

## Product recommendations

Products related to the one being viewed. It is on the product page when you install the theme.

- **Show complementary products**. Off by default. Off shows products related to this one, chosen by Shopify. On shows the products you pair with it in the **Search & Discovery** app. The section stays hidden when there is nothing to show.
- **Products per row**. **3**, **4** (default) or **5**. On large screens. The section shows this many products.
- **Mobile layout**. **Two columns** (default), **Stack** or **Swipe**.

**Header** (fixed block): **Alignment**, **Line above the heading**, **Heading** and **Heading size** (**Small**, **Medium**, **Large** or **Extra large**).

## Rich text

A heading, text and a button.

- **Width**. **Narrow** (default), **Page** or **Wide**.
- **Alignment**. **Left** (default) or **Center**.

## Spotlight

A photo beside text: a maker, a place, a story.

- **Width**. **Page** (default) or **Wide**.
- **Media position**. **Left** (default) or **Right**.
- **Column widths**. **Wider text** (default) or **Equal**.

Its fixed **Image** block holds the photo (2400 x 1600px .jpg recommended).

## Other pages

These sections belong to one kind of page. You will find them when you open that page in the theme editor.

### Article

A blog post: its title, author and date, excerpt and image, the text, and comments when the blog has them turned on.

- **Alignment**. **Left** or **Center** (default). Where the text column is on large screens. The text itself is never centered.

Add a **Products in this post** block to show up to three products the post is about. With **Alignment** set to **Left**, they are beside the text on large screens. **Heading**: without one, it says "In this story". **Products**: choose them, or connect the setting to a metafield that lists products.

### Article navigation

Links to the previous and next post, under a post.

- **Information shown**. **Heading**, **With date** or **With date and image** (default).

### Blog

The list of posts in a blog, nine to a page.

- **Information shown**. **Heading and image**, **With excerpt** (default) or **With author**, as in Blog posts.

### Collections page

The page that lists all your collections. Empty collections are left out.

- **Collections per row**. **3** (default), **4** or **5**. On large screens. Smaller screens show fewer.
- **Image shape**. **Square (1:1)**, **Portrait (4:5)** (default), **Landscape (3:2)** or **Wide (16:9)**.

### Page

A standard page's title and content, in one column of text. It has no settings and uses the **Default color scheme** from theme settings. You can add app blocks and Custom Liquid blocks.

Mammoth also comes with a **contact** template, which has a Contact form and a Large text with image section, and an **about** template, which has Rich text, Large text with image, Media grid and Media with text sections. To use one, open the page in **Online Store > Pages** and choose it under **Theme template**.

### Page not found

Shown when an address does not exist.

- **Navigation**. Its top-level links show as suggested pages, before the link to the home page.
- **Media position**. **Left** or **Right** (default). Add an **Image** block to show a picture beside the text.

### Password page

Shown while your store is password protected.

- **Column widths**. **Equal** (default), **Wider media**, **Mostly media** or **Wider text**. Add an **Image** block to show a picture beside the form.
- **Media position**. **Left** (default) or **Right**.
- **Overlay**. **None**, **Gradient** (default) or **Solid**. How the image is tinted behind text.
- **Information shown**. **Password form**, **With email signup** or **With signup and social media icons** (default).

### Gift card

The page a customer sees when they open a gift card they received. It shows the balance and the code, and has no settings.
