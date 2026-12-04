---
title: "Punchbowl sections"
description: "Settings of Punchbowl's own sections: Scrolling scene, Shop by need, Product set, Recipe or how-to, Recipes and how-tos, Made with this product, Large text list, Product facts, Details list, Image banner, Quotes and Video."
---

# Punchbowl sections

## Scrolling scene

The opening. See the full guide: [The scrolling scene](../scrolling-scene/).

- **Color scheme**
- **Blog post**. A post with a shopping list.
- **Shopping list color scheme**
- Fixed blocks: **Image and steps** (with up to four **Step** blocks), **Opening text** and **Shopping list**

## Shop by need

One need or problem, and the products for it. See the full guide: [Shop by need](../shop-by-need/).

- **Collection**. Its first four products are shown.
- **Color scheme**
- **Large text beside a single product**: From the product (default) or Typed here
- Fixed blocks: **Text**, and **Lines** for a single product

## Product set

Products laid out on one background. See the full guide: [Product set](../shop-by-need/#product-set).

- **The set**. A product that is the whole set, with its own price.
- **Color scheme**
- Fixed blocks: **Products on a background** (with up to five **Product in the set** blocks) and **Text**

## Recipe or how-to {#recipe-or-how-to}

One thing to make or do: its image on one side, its title and shopping list on the other. The products can be bought from here.

- **Blog post**. A post with a shopping list. See [The shopping list](../list/#metafields). Without one, the items you add to the Shopping list block are used.
- **Information shown**
  - **Shopping list**
  - **With excerpt** (default)
  - **With excerpt and text**: also the post's text, under the list
- **Media position**: Left (default) or Right
- **Color scheme**
- Fixed blocks: **Image** and **Shopping list**

The **Image** block has one setting, **Image**. Use it to replace the blog post's image, or to add one when no blog post is chosen. Without any image, the list stands alone in the middle, and **Media position** does nothing.

**Examples.** A food store shows the dish of the month with With excerpt and text. A skincare store shows the evening routine. A yarn store shows its simplest pattern. A plant store shows how to repot.

## Recipes and how-tos {#recipes-and-how-tos}

The newest post of a blog as a large image, and the next few as a short list beside it. It works for any blog, also for posts without a shopping list.

- **Blog**
- **Number of posts**: Three, Four (default) or Five
- **Color scheme**
- Fixed block: **Section header**

Each post shows its title, its excerpt and its time, if `custom.time` is filled in. The text of the large one stands on the **Overlay color scheme** from the theme settings.

## Made with this product {#made-with-this-product}

For product pages. It looks through the newest 50 posts of a blog and shows up to four whose shopping list has the product on the page. When there is only one, its whole list is shown and can be bought.

- **Blog**
- **Color scheme**
- Fixed block: **Section header**

When no post uses the product, customers don't see the section, and the theme editor says so. You can leave it on the template for all products.

It looks at `custom.list_products`. A product that is only named in the text of a list is not found.

## Large text list {#large-text-list}

A small heading and a few very large lines.

- **Lines**
  - **From the product** (default): the product's Uses metafield (`custom.uses`), up to five lines
  - **Typed here**: your own lines
- **Color scheme**
- Fixed blocks: **Section header** and **Lines**

Each **Line** block has a **Text**, a **Link** and a **Small text at the end**, such as a price.

On a product without uses, customers don't see the section when it is set to From the product. On a page without a product, your own lines are shown with both settings.

## Product facts {#product-facts}

An image and a list of facts.

- **Facts**
  - **From the product** (default): the product's Facts metafield (`custom.facts`)
  - **Typed here**: your own rows, the same on every product
- **Color scheme**
- Fixed blocks: **Image**, **Section header** and **Rows**

**Image** has one setting, **Image**. Without one, a product page shows the product's second image. **Rows** holds **Row** blocks, each with a **Heading**, a **Text** and a **Small text at the end**.

On a product without facts, customers don't see the section when it is set to From the product.

## Details list {#details-list}

A statement on one side and a short list on the other: opening hours, what is in stock this month, where things come from.

- **Color scheme**
- Fixed blocks: **Section header** for the statement, and **Rows**

**Rows** has a **Heading** and **Row** blocks. Each **Row** has a **Heading** (the name), a **Text** and a **Small text at the end**.

| Store | Heading | Text | Small text at the end |
| --- | --- | --- | --- |
| Food | Olive oil | Pressed in October | 400 tins |
| Skincare | Refills | Send three empties back | Free |
| Yarn | Saturday | Open table, bring your knitting | 10 to 4 |
| Plants | Ferns | Back in stock | March |

## Image banner {#image-banner}

An image as large as the screen, with a heading, a text and links. Use it to open a page, or to end one.

- **Color scheme**. The heading, the text and the links take their colors from it. Pick one that reads well on your image.

**Image** (fixed block)

- **Image**. 3200 x 1800px .jpg.
- **Mobile image**. A tall photo, 1600 x 2850px .jpg. Without it, the first image is used.
- **Shape of the object**
  - **Whole picture** (default): for any photo. The heading stands on it, and the text stands on a corner of plain color, so it can be read. Set the image's focal point to choose what stays in view.
  - **Round** and **Square**: for an object photographed from straight above. The heading passes behind a round object and stands beside a square one, as in the Scrolling scene.
- **Heading, above the object** and **Heading, below the object**. Two short parts. With Whole picture, a long heading wraps.

**Text** (fixed block) takes **Text** and **Button** blocks. A new banner starts with **Style** Link; Primary and Secondary show a real button. On a phone held sideways the text is left out and the links stay.

Other blocks you add to the section stand under the image.

When the banner is the first section of a page, its heading is the page's main heading. With Round or Square, the header has no background until the banner has passed. With Whole picture, the header keeps its own background.

| Store | Image | Shape of the object | Heading |
| --- | --- | --- | --- |
| Food | An empty plate with crumbs | Round | All / gone |
| Skincare | A wet bathroom tile | Square | That's / it |
| Yarn | A finished hat | Round | It's a / hat |
| Plants | A room full of plants | Whole picture | Come / in |

## Quotes: Testimonials, Press and logos {#quotes}

What customers and publications said, with their names, faces or logos. The **Add section** list has two entries: **Testimonials** and **Press and logos**. Both add the same section, called **Quotes**, with different blocks to start from.

- **Layout**: Grid (default) or Carousel
- **Color scheme**
- Fixed blocks: **Section header** and **Quotes**, which holds **Quote** blocks

Each **Quote** block has four settings. What you fill in decides what is shown:

| You fill in | Customers see |
| --- | --- |
| **Quote** and **Who said it** | The words, then the name. Short quotes are larger. |
| **Quote**, **Who said it** and **Image** | The same with a small square face, or with a logo when the image is wider than it is tall |
| **Image** only, and **Who said it** | The logo. The name is read out by screen readers. |
| **Who said it** only | The name in large type |
| Nothing | Nothing. A note in the theme editor says so. |

- **Link** leads to the article or the review.
- **Image**: 480px wide .png. For a logo, use a transparent background. On a dark color scheme, use a light logo.
- Quotation marks are added in the language of the page, unless the quote starts with its own.
- **Grid** puts three quotes in a row on large screens, two on tablets and one on phones. Logos and names come after the quotes.
- **Carousel** never moves on its own.
- On a light color scheme, a logo's white background disappears.

Use real quotes, word for word, and only from people who agreed.

## Video {#video}

A video that customers start themselves, with sound and the player's own controls.

- **Width**: Full (default) or Page
- **Color scheme**

**Video** (fixed block)

- **Heading**. Shown large above the video. Screen readers say it too.
- **Video**. A video you upload. If it is taller than wide, it stands beside its heading on large screens.
- **YouTube or Vimeo link**. Used when no video is uploaded. Nothing loads from YouTube or Vimeo until a customer presses play. Unlisted Vimeo links work.
- **Cover image**. 2400 x 1350px .jpg. Shown until the video plays. Without it, an uploaded video shows its first image.

A new section starts with an example video from YouTube. Replace it. With no video and no link, customers don't see the section.

For a short video without sound that plays on its own, use [Media with text](./standard#media-with-text).
