---
title: "Standard sections"
description: "Settings of Punchbowl's standard sections, and of the article, blog, page, collections, password and page-not-found pages."
---

# Standard sections

These are general sections for any page. Each one has a **Color scheme**. Most have a fixed **Section header** block at the top.

Settings that end in "per row" count the columns on large screens: 3, 4 or 5. Smaller screens show fewer. **Mobile layout** sets what happens on phones. **Image shape** offers Original, Square (1:1), Portrait (4:5), Landscape (3:2) and Wide (16:9).

## Accordion

Rows that open. Good for common questions, shipping and care.

- **Width**: Narrow (default) or Page
- **Keep one row open at a time**
- **Row** blocks: **Heading**, **Text**, **Open by default**

## Blog posts

One row of the newest posts of a blog.

- **Blog**
- **Posts per row**: 3 (default), 4 or 5. The section shows this many posts.
- **Mobile layout**: Stack (default), Two columns or Swipe
- **Image shape**: Landscape (3:2) by default
- **Information shown**: Title and image, With excerpt (default) or With author. With excerpt also shows the first tag and the reading time.

To hide dates or authors everywhere, use **Theme settings > Blog posts**.

For recipes and how-tos, [Recipes and how-tos](./signature#recipes-and-how-tos) is usually the better choice.

## Collection list

Collections as tiles.

- **Layout**: Grid (default) or Carousel
- **Collections per row**: 3, 4 (default) or 5
- **Mobile layout**: Two columns (default), Stack or Swipe. Only with Grid.
- **Image shape**: Square (1:1) by default
- **Collection** blocks: **Collection**; **Image**, **Heading** and **Text** to replace the collection's own; **Tile size**
- **Link tile** blocks: a plain tile that leads to any page, with **Heading**, **Text**, **Link**, **Tile size** and **Color scheme**

**Tile size** works in a grid on tablets and larger screens: Wide takes two columns, Tall two rows, and Feature both. On phones and in a carousel every tile is the same.

## Contact form

Shopify's contact form. Messages go to your store's sender email address.

- **Width**. Narrow (default) puts the form beside its heading on large screens. Page lays it across the whole page, under the heading.
- **Alignment**: Left (default) or Center
- **Information shown**: Name, email, message; With phone (default); or With phone and subject

The **contact** page template has this section already.

### Your own fields {#contact-fields}

Add blocks to ask for anything else. They stand above the message.

| Block | Settings |
| --- | --- |
| **Text field** | **Name**, **Show as a large box**, **Required** |
| **Dropdown** | **Name**, **Choices** (separate them with commas), **Required** |

**Name** is shown above the field, and before the answer in the email you get. Give each field its own name.

| Store | Block | Name | Choices |
| --- | --- | --- | --- |
| Food | Dropdown | Topic | An order, Wholesale, Something else |
| Skincare | Text field, large box | What are you using now? | |
| Yarn | Text field | Dye lot number | |
| Plants | Dropdown | Where is your plant? | By a window, In a dark corner, Outside |

Don't ask for passwords or card numbers in a form.

## Custom Liquid

For an app's snippet or your own code.

- **Liquid code**

## Featured collection

Products from a collection.

- **Collection**
- **Layout**: Grid (default) or Carousel
- **Products per row**: 3, 4 (default) or 5
- **Rows**: 1, 2 (default) or 3. Only with Grid.
- **Mobile layout**: Two columns (default), Stack or Swipe. Only with Grid.

## Featured product

One product with its media and buying options, on any page.

- **Product**
- **Width**: Page (default) or Wide
- **Media position**: Left (default) or Right
- **Column widths**: Equal (default), Wider media or Wider text
- Fixed blocks: **Product media** and **Product information**

**Product information** takes Product vendor, Product title, Product price, Variant picker, Quantity selector, Volume pricing, Buy buttons, Pickup availability, Description, Text, Collapsible row, Custom Liquid and app blocks. The other [product blocks](./product-page#blocks) are for the product page only.

## Icon list

Short promises with an icon.

- **Items per row**: 3, 4 (default) or 5
- **Mobile layout**: Stack (default) or Two columns
- **Alignment**: Left (default) or Center
- **Icon item** blocks: **Icon**, **Heading**, **Text**

Icons: Shield, Wrench, Delivery truck, Return arrow, Parcel, Card, Lock, Speech bubble, Leaf, Globe, Mountain, Water drop, Gift, Recycle, Clock and Star.

## Media grid

Images and short texts as tiles of different sizes.

- **Width**: Full (default), Page or Wide. Full runs to the edges of the screen without gaps.
- **Tile** blocks: **Image**, **Heading**, **Text**, **Link**, **Tile size** (Standard, Wide, Tall or Feature), **Color scheme**

## Media with text

An image or a video beside text.

- **Width**: Page (default), Wide or Full
- **Column widths**: Wider media (default), Equal, Mostly media or Wider text
- **Media position**: Left (default) or Right
- **Image shape**: Portrait (4:5) by default
- Fixed block **Media**: **Image** and **Video**. The video plays without sound, over and over, while it is on screen, and has a pause button. Customers who ask for reduced motion see the image.

For a video with sound, use [Video](./signature#video).

## Multi-column

A row of columns.

- **Columns per row**: 3 (default), 4 or 5
- **Image shape**: Landscape (3:2) by default
- **Mobile layout**: Stack (default) or Two columns
- **Column** blocks: **Image**, **Heading**, **Text**, **Link**. Without an image you can choose an **Icon**.

## Newsletter

An email signup. Addresses are added to your customers in the Shopify admin.

- **Width**. Narrow stacks the form under the text. Page (default) and Wide set it beside the text on larger screens.

## Process steps

Numbered steps in a row: how an order works, how something is made. For steps with a shopping list, use a [recipe or how-to](../recipes-and-how-tos/).

- **Steps per row**: 3 (default), 4 or 5
- **Mobile layout**: Stack (default) or Two columns
- **Alignment**: Left (default) or Center
- **Step** blocks: **Image**, **Image shape**, **Heading**, **Text**. The numbers follow the order of the blocks.

## Product recommendations

For product pages. One row of products that Shopify picks for the product on the page.

- **Show complementary products**. Off (default): related products. On: the products you pair with this one in the **Search & Discovery** app.
- **Products per row**: 3, 4 (default) or 5. The section shows this many products.
- **Mobile layout**: Two columns (default), Stack or Swipe
- Fixed block **Header**: **Alignment**, **Line above the heading**, **Heading**, **Heading size** (Small, Medium, Large or Extra large)

The section is not shown when there is nothing to recommend. A new store needs some time before Shopify has related products.

## Rich text

A heading, text and buttons.

- **Width**: Narrow (default), Page or Wide
- **Alignment**: Left (default) or Center

For one very large sentence, use Wide and a Heading block with **Size** set to Extra large.

## Spotlight

A photo of a person or place beside their words.

- **Width**: Page (default) or Wide
- **Media position**: Left (default) or Right
- **Column widths**: Wider text (default) or Equal

## Other pages {#other-pages}

### Article

Blog posts on the default template.

- **Alignment**. Center (default) keeps the text column in the middle of the page. Left lines it up with the title. The text itself is never centered.
- **Color scheme**

The page shows the title, author, date, image, text, tags, share links and, if the blog allows them, comments. For posts with a shopping list, use the [shopping-list template](../recipes-and-how-tos/). To hide the author or the date, use **Theme settings > Blog posts**.

Below it, **Article navigation** links to the previous and next post. **Information shown**: Title, With date, or With date and image (default).

### Blog

Posts nine to a page, with the blog's tags as filters.

- **Information shown**: Title and image, With excerpt (default) or With author
- **Color scheme**

### Page

The title and content of a page. It has no settings and uses the default color scheme. Add other sections under it.

Two page templates come with the theme. Choose them on the page in the admin, under **Theme template**:

- **contact**: the page's text and a Contact form
- **about**: the page's text, a Large text list, a Details list and a Product set

### Collections page

All collections of your store as tiles, 24 to a page. Empty collections are left out. Customers find it at `/collections`.

- **Collections per row**: 3 (default), 4 or 5
- **Image shape**: Square (1:1), Portrait (4:5) (default), Landscape (3:2) or Wide (16:9)
- **Color scheme**

### Password page {#password-page}

Shown to visitors while your store has password protection.

- **Column widths** and **Media position**, for the image beside the form
- **Overlay**: None, Gradient or Solid, over that image
- **Information shown**: Password form, With email signup, or With signup and social media icons
- **Color scheme**

Add an **Image** block to show an image beside the form. Text you add after it stands on the image. Change the heading in the **Section header** block. The message from **Online Store > Preferences** is shown too, if you wrote one. The page has no header and footer.

### Page not found

- **Menu**. Its top-level links are shown as suggestions.
- **Media position**: Left or Right (default)
- **Color scheme**

Add an **Image** block for an image beside the text.
