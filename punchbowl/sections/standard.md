---
title: "Standard sections"
description: "Settings of Punchbowl's standard sections, and of the article, blog, page, collections, password and page-not-found pages."
---

# Standard sections

These are general sections for any page. Each one has a **Color scheme**. Most have a fixed **Section header** block at the top.

**Density** sets the number of columns on wide screens: Roomy 3, Standard 4, Compact 5. **Mobile layout** sets what happens on phones.

## Accordion

Rows that open. Good for common questions, shipping and care.

- **Width**: Narrow (default) or Page
- **Keep one row open at a time**
- **Row** blocks: **Heading**, **Text**, **Open by default**

## Blog posts

One row of the newest posts of a blog.

- **Blog**, **Density**, **Media ratio**
- **Mobile layout**: Stack (default), Two columns or Swipe
- **Detail**. Minimal: image, date and title. Standard: also the first tag, the reading time and the excerpt. Complete: also the author.

For recipes, [Recipe list](./signature#recipe-list) is usually the better choice.

## Collection list

Collections as tiles.

- **Layout**: Grid (default) or Carousel
- **Density**, **Mobile layout**, **Media ratio**
- **Collection** blocks: **Collection**; **Image**, **Heading** and **Text** to replace the collection's own; **Tile size**
- **Link tile** blocks: a plain tile that leads to any page, with **Heading**, **Text**, **Link**, **Color scheme** and **Tile size**

In this section, **Tile size** Wide and Feature take two columns. Tall is the same as Standard.

## Contact form

Shopify's contact form. Messages go to your store's sender email address.

- **Width**: Narrow (default) or Page
- **Alignment**: Start (default) or Center
- **Detail**. Minimal: name, email and message. Standard: also a phone number. Complete: also a subject.

The **contact** page template has this section already.

## Custom Liquid

For an app's snippet or your own code.

- **Liquid code**

## Featured collection

One row of products from a collection.

- **Collection**, **Density**
- **Layout**: Grid (default) or Carousel
- **Mobile layout**: Two columns (default), Stack or Swipe

## Featured product

One product with its pictures and buying options, on any page.

- **Product**
- **Width**: Page (default) or Wide
- **Media position**: Start (default) or End
- **Column split**: Equal (default), Wider media or Wider text
- Fixed blocks: **Pictures** and **Product information**, which takes the [product blocks](./product-page#blocks)

## Icon list

Short promises with an icon.

- **Density**
- **Mobile layout**: Stack (default) or Two columns
- **Alignment**
- **Icon item** blocks: **Icon**, **Heading**, **Text**

Icons: Shield, Wrench, Delivery truck, Return arrow, Parcel, Card, Lock, Speech bubble, Leaf, Globe, Mountain and Water drop.

## Media grid

Pictures and short texts as tiles of different sizes.

- **Width**: Full (default), Page or Wide. Full runs to the edges of the screen without gaps.
- **Tile** blocks: **Image**, **Heading**, **Text**, **Link**, **Color scheme**, **Tile size** (Standard, Wide, Tall or Feature)

## Media with text

A picture or a video beside text.

- **Width**: Page (default), Wide or Full
- **Column split**: Wider media (default), Equal, Mostly media or Wider text
- **Media position**: Start (default) or End
- **Media ratio**
- Fixed block **Media**: **Image** and **Video**. The video plays without sound, over and over, while it is on screen, and has a pause button. Customers who ask for reduced motion see the image.

## Multi-column

A row of columns.

- **Density**, **Media ratio**
- **Mobile layout**: Stack (default) or Two columns
- **Column** blocks: **Image**, or an **Icon** when there is no image; **Heading**, **Text**, **Link**

## Newsletter

An email signup. Addresses are added to your customers in the Shopify admin.

- **Width**. Narrow stacks the form under the text. Page (default) and Wide set it beside the text on larger screens.

## Process steps

Numbered steps in a row: how an order works, how something is made. For steps with a list and products, use a [recipe page](../recipes/).

- **Density**, **Alignment**
- **Mobile layout**: Stack (default) or Two columns
- **Step** blocks: **Image**, **Media ratio**, **Heading**, **Text**. The numbers follow the order of the blocks.

## Product recommendations

For product pages. One row of products that Shopify picks for the product on the page.

- **Show complementary products**. Off (default): related products. On: the products you pair with this one in the **Search & Discovery** app.
- **Density**. It also sets how many are shown: 3, 4 or 5.
- **Mobile layout**: Two columns (default), Stack or Swipe
- Fixed block **Header**: **Line above the heading**, **Heading**, **Emphasis**, **Alignment**

The section is not shown when there is nothing to recommend. A new store needs some time before Shopify has related products.

## Rich text

A heading, text and a button.

- **Width**: Narrow (default), Page or Wide
- **Alignment**: Start (default) or Center

For one very large sentence, use Wide and a Heading block with **Emphasis** set to Display.

## Spotlight

A photo of a person or place beside their words.

- **Width**: Page (default) or Wide
- **Media position**: Start (default) or End
- **Column split**: Wider text (default) or Equal

## Other pages {#other-pages}

### Article

Blog posts on the default template.

- **Alignment**: Center or Start. It moves the title. The text always starts at the reading edge.
- **Color scheme**

The page shows the title, author, date, picture, text, tags, share links and, if the blog allows them, comments. For posts with a list, use the [recipe template](../recipes/).

Below it, **Article navigation** links to the previous and next post. **Detail**: Minimal shows the title, Standard also the date, Complete also a small picture.

### Blog

Posts nine to a page, with the blog's tags as filters.

- **Detail**, as in Blog posts
- **Color scheme**

### Page

The title and content of a page. It has no settings and uses the default color scheme. Add other sections under it.

Two page templates come with the theme. Choose them on the page in the admin, under **Theme template**:

- **contact**: the page's text and a Contact form
- **about**: the page's text, a Large text list, a Details list and a Product set

### Collections page

All collections of your store as tiles, 24 to a page. Empty collections are left out. Customers find it at `/collections`.

- **Density**, **Media ratio**, **Color scheme**

### Password page {#password-page}

Shown to visitors while your store has password protection.

- **Detail**. Minimal: the password form. Standard: also an email signup. Complete: also your social media links.
- **Column split** and **Media position**, for the picture beside the form
- **Overlay**: None, Gradient or Solid, over that picture
- **Color scheme**

Add an **Image** block to show a picture beside the form. Text you add after it stands on the picture. Change the heading in the **Section header** block. The message from **Online Store > Preferences** is shown too, if you wrote one. The page has no header and footer.

### Page not found

- **Menu**. Its top-level links are shown as suggestions.
- **Media position** and **Color scheme**

Add an **Image** block for a picture beside the text.
