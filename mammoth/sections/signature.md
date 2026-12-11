---
title: "Mammoth sections"
description: "Reference for Mammoth's own sections: Hero, Large text, Product showcase, Collection mosaic, Numbers, Product with details, Close-up images, Tabbed collections, Blog post highlight, Image banner, Before and after, Video, Shop the set, Specifications, Press and logos, Testimonials, Scrolling text, Large text with image and FAQ."
---

# Mammoth sections

These sections are designed around the line products stand on. Settings are listed in the order you see them in the theme editor.

**In every section here:**

- **Color scheme** is the last setting of the section. It is listed below only where a new section starts with a scheme other than Scheme 1. See [Color schemes](../customizing/color).
- The space above and below follows **Theme settings > Layout > Section spacing**.
- Some blocks are always there and cannot be removed or moved. They are called fixed blocks below.
- Many sections have a fixed **Section header** block with a **Line above the heading** and a **Heading**. Leave one empty to hide it.
- You can also add **Heading**, **Subheading**, **Text**, **Button**, **Image** and the other [shared blocks](./#shared-blocks), and blocks from your apps.

## Hero

The top of a page. A large heading of two or three lines, with a product standing on the line beside or under it, and a short text.

- **Layout**.
  - **One tall product** (default): the product stands beside the heading.
  - **One wide product**: the product stands under the heading.
  - **Several products in a row**: products stand in a row under the heading. Add **Another product** blocks.
- **Color scheme**. Default: Scheme 3.

**Heading** (fixed block)

- **Heading**. Two or three short lines, each on its own row. The last line stands on the line with the product. When the Hero is the first section of the home page, this is the page's main heading.

**Product** (fixed block)

- **Position of the products**. **Spread out** (default), **Left**, **Center** or **Right**. On large screens, with one or two products. Shown with the layout **Several products in a row**.
- **Product**. Its name, price and add button are under it.
- **Image**. Without one, the product's first image is used. 1280 x 1600px .png recommended, with a transparent background and little space around the product.
- **Mobile image**. Optional. 800 x 1000px .png recommended, with a transparent background. For a wide product, one turned toward the camera is easier to see.

**Text beside the heading** (fixed block)

- **Style**. **One line and a link** (default), **List of facts** or **Text and a button**. On phones, only the button shows.
- **Line above the text**. A few words over the text.
- **Text**. For **List of facts**, type one to a line, such as `Height: 12 in`.
- **Button label** and **Button link**. Without a link, the button goes to all products.

**Another product** (a block you add, for **Several products in a row**)

- **Product**, **Image** and **Mobile image**, as above.
- **Show on phones**. On by default. Turn it off when the row is too full on a phone.

You can add up to four blocks to a Hero.

**Tips**

- The product is placed so that no letter of the heading is hidden. Shorter last lines give the product more room.
- The header can be transparent over the Hero. See [Header](./header-footer#header).
- Use a tall product for **One tall product**, and a wide, low product for **One wide product**.

## Large text

Two or three large lines. Use it once on a page to say what you sell or stand for.

- **Height**. **Small** (default): as tall as its lines. **Large**: fills the screen.
- **Color scheme**. Default: Scheme 7, the accent color.

**Labels** (fixed block)

- **Left label**. A short label above the text, such as what you sell, or where.
- **Right label**. Optional, at the other end of the same row.

**Text** (fixed block)

- **Text**. Two or three short lines, each on its own row. The last line stands on the line at the bottom. On a product page, leave it empty to show each product's Studio note (`custom.studio_note`). A product without one shows no Large text section. See [Product data](../product-data/#custom-studio-note).

## Product showcase

Products from one collection, each standing on the line with its label under it.

- **Layout**.
  - **One large product and five small** (default): the first product is large.
  - **One row to scroll (up to 12)**: one row that scrolls sideways and ends with a card that links to the collection.
  - **Grid (8 products)**: products in rows.

**Products** (fixed block)

- **Collection**. Products show in the collection's own order.
- **Image style**. **Cut-outs on a line** (default), **Whole image** or **Cropped to 4:5**. See [Three ways an image is shown](../shelf/#three-ways-an-image-is-shown).
- **Link label**. The words of the link to the collection. Default: View all.
- **Image on the last card**. Optional. 800 x 1000px .png recommended, with a transparent background. Not used in the grid. With one large product, the last card shows when there are 2, 4 or 6 products.

**Tips**

- The collection's sort order in the Shopify admin decides which product is first. Set the collection to manual sorting to choose.
- Where a product has color swatches, customers can change the color here without leaving the page.

## Collection mosaic

Collections as tiles: one large tile in the accent color and up to four smaller ones.

- **Layout**.
  - **List, large tile and row** (default): a list of collections at the left, the large tile beside it, the other tiles in a row under it.
  - **Large tile beside small ones**: the large tile, with the others two by two beside it.
  - **One row**: all tiles in one row. The large tile is twice as wide.
- **List of collections**. Used with **List, large tile and row**. Up to eight collections, numbered, with their product counts. Start with the large tile's collection. The list does not show on phones.
- **Change the large tile on hover**. On by default. Pointing at a collection in the list shows it in the large tile. Shown with **List, large tile and row**.

**Large tile** (fixed block)

- **Collection**.
- **Image**. A cut-out (.png with a transparent background) stands on the line; a photo fills the tile. Without one, the product's or the collection's image is used. 1280 x 1600px recommended.
- **Product**. Optional. Its name and price are shown.
- **Heading**. Without one, the collection's title is shown. One short word reads best.

The large tile takes the **Accent color scheme** from **Theme settings > Heading proportions, accent and motion**.

**Collection tile** (up to four)

- **Collection**.
- **Image**. A cut-out stands on the line; a photo fills the tile. Without one, the collection's image is used. 960 x 1200px recommended.
- **Heading**. Without one, the collection's title is shown.

## Numbers

Large numbers, with a product standing beside them. Good for dimensions, temperatures, years and counts.

- **Layout**.
  - **Large numbers** (default): the numbers under each other with a text beside each, and the product at the right.
  - **Numbers on a scale**: the numbers in one row, each over a scale, with the product at the end of the row.
  - **List beside the product**: a ruled list with the product at its left.
- **Color scheme**. Default: Scheme 3.

**Product** (fixed block)

- **Product**. Its name, price and add button are under it. Its color swatches change the image in place.
- **Image**. Without one, the product's image is used. 920 x 1150px .png recommended, with a transparent background.

**Number** (blocks you add; one to three read best)

- **Number**. A number such as 1,280, or a short word. Five characters at most reads best.
- **Unit**. Optional, such as mm, kg or hours.
- **Text**. A few words on what the number measures.
- **Scale filled**. **None** (default), or 10% to 100%. How far the bar on the scale is filled. Shown with **Numbers on a scale**.

Without a Number block, the section does not show.

## Product with details

One product with a large photo, numbered pins on its details, a list of those details, and its options and add button.

- **Layout**.
  - **Image beside the details** (default).
  - **Image to the edge, details on a card**: the photo runs to the edge of the screen, with the details on a card over it.
  - **Details on both sides**: the photo in the middle, the details at its left and right.
- **Product**. On a product page, leave it empty to show that page's product.
- **Media position**. **Left** or **Right** (default). Not used with **Details on both sides**.
- **Color scheme**. Default: Scheme 2.

**Section header** (fixed block): **Line above the heading**, **Heading** and **Text**.

**Image** (fixed block)

- **Image**. Without one, the product's first image is used. 1440 x 1800px .jpg recommended.

**Details** (fixed block)

The details come from the product's Specifications metafield (`custom.spec_rows`): up to eight, each with a name, a value and the place of its pin. See [Product data](../product-data/#custom-spec-rows). Without the metafield, the section shows the photo, the text and the add button, with no pins.

**Options and add button** (fixed block)

Shows the product's options and its add to cart button. A product whose only option is a color with swatches uses the swatches under the photo instead.

## Close-up images

Close-up photos of materials, finishes and parts, each with a short text.

- **Layout**.
  - **Side by side** (default): the photos next to each other, their text under them.
  - **One large image**: the first photo large, with the text of all of them beside it.
  - **Full-width strip**: one strip of wide photos from edge to edge, their text in a row under it.
- **Color scheme**. Default: Scheme 2.

The first six images show. On phones, **Side by side** and **Full-width strip** swipe.

**Images** (fixed block) holds the **Image** blocks. In each:

- **Image**. 1600 x 2000px .jpg recommended.
- **Heading**. A few words that name the detail.
- **Text**. A sentence on what the photo shows.

**Tip**: set the focal point of each image (click the image in the editor, then **Edit**), so the part you care about stays in view.

## Tabbed collections

Two to four collections. Each shows its first four products on one line.

- **Layout**.
  - **Tabs above** (default): the collection names in a row above the products. Choosing one changes the products.
  - **Tabs beside**: the names, numbered, in a column beside the products on large screens.
  - **All collections**: every collection shown, one row each.

On phones each row swipes.

**Collections** (fixed block) holds the **Collection** blocks. Only the first four are used. In each:

- **Collection**. Its first four products show.
- **Name**. Optional. Without one, the collection's title is shown.
- **Image style**. **Cut-outs on a line** (default), **Whole image** or **Cropped to 4:5**.

## Blog post highlight

One main post from your blog, and a list of others.

- **Layout**.
  - **Large heading beside the list** (default): the main post's title as a large heading, the other posts in a list beside it.
  - **Numbered list**: a numbered list of posts, without a main post.
  - **One line and a link**: the main post's title on one line, and a link to the blog.
- **Blog**. Its newest posts are listed, up to six, until you add posts yourself.

**Main post** (fixed block)

- **Blog post**. Its title becomes the heading. Without one, the blog's newest post is used.
- **Line above the heading**. Default: From the journal.
- **Heading**. Used when there is no post.
- **Text**. One line under the heading. Not used with **One line and a link**.
- **Image**. Shown with **Large heading beside the list**. Without one, the post's own image is used. 1000 x 1250px .jpg recommended.

**Post in the list** (blocks you add)

- **Blog post**. Its title, first tag and reading time are shown.
- **Heading**, **Topic** and **Link**. Used when there is no post, for example to link to a page instead.

## Image banner

A large image with text.

- **Layout**.
  - **Text over the image** (default): the text uses the **Overlay color scheme** from theme settings.
  - **Text under the image**.
  - **Text beside the image**.
  - **Wide image (21:9), text under it**: the image fills the width of the screen, as long as the file is wide enough. On phones it is less wide.
- **Height**. **Small**, **Medium** (default) or **Large**. Not used with the wide image.
- **Media position**. **Left** or **Right** (default). The side the image is on. When the text is over or under the image, the text goes to the other side.
- **Color scheme**. Not used with **Text over the image**.

**Image** (fixed block)

- **Image**. 3200 x 1800px .jpg recommended. For the wide image, 3200 x 1370px. Set the focal point to choose what stays in view when it is cropped.
- **Mobile image**. Optional. Replaces the image on phones. 1500 x 1900px .jpg recommended.

Add **Heading**, **Text** and **Button** blocks for the words.

**Tips**

- For **Text over the image**, choose an image with a calm area where the text will be.
- On a product page, you can connect **Image** to a product metafield that holds a file. A product without an image then shows no banner.

## Before and after

Two images of the same thing, compared.

- **Layout**.
  - **Slide to compare** (default): one image over the other, with a handle that moves the edge between them.
  - **Side by side**: the two images next to each other.
  - **Day to dusk, on scroll**: the section holds still while the page scrolls. The background changes to the **Dusk colors** and the second image fades in over the first. Visitors who ask their device for less motion, or a store with **Animations** set to Off, see the two images side by side.
- **Color scheme**. Default: Scheme 5.
- **Dusk colors**. The color scheme the section ends on. Choose a darker scheme than **Color scheme**. Default: Scheme 3. Shown with **Day to dusk, on scroll**.

Its fixed **Section header** block has an **Alignment** (**Left** or **Center**) and holds a Subheading and a Heading block.

**Images** (fixed block)

- **First image** and **Second image**. Photograph both from the same place and export them at the same size. 2760 x 1553px recommended.
- **First label** and **Second label**. Such as Before and After.

**Tip**: it does not have to be before and after. Two finishes, two sizes, or empty and full work as well. Name the labels to match.

## Video

A video, uploaded to Shopify or linked from YouTube or Vimeo.

- **Layout**. **Page width** (default), **Full width** or **Beside the text**.
- **Media position**. **Left** (default) or **Right**. Shown with **Beside the text**.
- **Color scheme**. Default: Scheme 3.

**Video** (fixed block)

- **Video**. An uploaded video. It plays on a loop without sound while it is on screen. The sound is on once a visitor presses Play. It is used before the link below.
- **YouTube or Vimeo link**. A new section starts with a sample video: replace it with your own. Nothing loads from YouTube or Vimeo until a visitor presses Play, so add a cover image.
- **Cover image**. Without one, an uploaded video shows its first frame. 2950 x 1660px .jpg recommended.
- **Caption**. Says what the video shows.
- **Captions file**. Shown when there is an uploaded video. Link to a .vtt file from **Content > Files**. For YouTube or Vimeo, add captions there.

Add **Subheading**, **Heading**, **Text** and **Button** blocks for the words.

A video waits for Play when the visitor's device asks for less motion, or when **Animations** is Off in theme settings.

## Shop the set

One photo with several products in it. Each product has a numbered pin and is listed with its price and an add button. Under them are the total price and an **Add all** button.

- **Layout**.
  - **List beside the image** (default).
  - **List under the image**.
  - **Pins on the image only**: each pin opens its product on the photo.
- **Media position**. **Left** (default) or **Right**. Shown with **List beside the image**.
- **Color scheme**. Default: Scheme 5.

On phones the list is always under the image.

**Image and products** (fixed block)

- **Image**. One photo with every product in it. 2400 x 1030px .jpg recommended.
- **Mobile image**. Optional. The same products in a tall photo. 1000 x 1250px .jpg recommended.
- **Image position on phones**. **Left**, **Center** (default) or **Right**. The part that shows first; customers can swipe to the rest. Not used with a mobile image.

It holds the **Product** blocks. The first five products show. In each:

- **Product**. Its first available variant is listed and added.
- **Pin**. **No pin** (default) lists the product without a pin, so choose one for each product in the photo. **Automatic** spreads the pins evenly across the image, in the order of the list. **Place it yourself** shows **Horizontal position** (from the left) and **Vertical position** (from the top). **Place it yourself, phones separately** adds **Horizontal position on phones** and **Vertical position on phones**, for the mobile image.

**On a product page**

- The page's own product is left out of the list. If fewer than two products that can be bought are left, the section does not show.
- A product can have a set of its own, which replaces the products and the image there. See [Product data](../product-data/#product-sets).
- When that set has a name, the name is the heading and the line above it reads Shop the set. The heading and text you typed in the section show only on products without a named set, so one product template never names another product's set.

**Tip**: choose **Place it yourself** and move the sliders while you watch the pin in the preview.

## Specifications

A table of facts about a product: materials, dimensions, care, origin.

- **Layout**.
  - **One table** (default): with the product's image beside it on larger screens.
  - **Two columns**: the rows in two tables next to each other. Shows no product image.
  - **Beside the product**: the product stands on the line, the table is beside it.
- **Show rows from**. **This section** (default): the rows you add here. **The product**: the product's Specifications metafield (`custom.spec_rows`). A product without one shows no table. See [Product data](../product-data/#custom-spec-rows).
- **Product**. On a product page, leave it empty to show that page's product.
- **Color scheme**. Default: Scheme 2.

**Table** (fixed block)

- **Image**. Without one, the product's first image is used. 800 x 1000px .png recommended, with a transparent background. Not used with **Two columns**.

It holds the **Row** blocks. In each:

- **Name**, as in Size.
- **Value**. A few words: a measure, a material, a place.

**Tip**: Mammoth's product page already has a Specifications section with **Show rows from** set to **The product**. Fill in the metafield, and each product shows its own facts. Up to 24 rows show.

## Press and logos

A thin row of publications that have featured you.

- **Layout**. **Logos**: each logo in the text color. **Names** (default): the names of the publications. **Names and quotes**: each name over a short line from the piece.

**Publications** (fixed block)

- **Heading**. Without one, it says "As seen in", in the customer's language.

It holds the **Publication** blocks. Three to eight read best. In each:

- **Name**.
- **Logo**. Shown with the layout **Logos**. 320 x 120px .png recommended, with a transparent background, or .svg. The logo's shape is filled with the text color, so its own colors do not show. Without a logo, or with a .jpg, the name is shown.
- **Quote**. Shown with the layout **Names and quotes**. Ten words at most.
- **Link**.

## Testimonials

One to three quotes from customers, makers or critics.

- **Layout**. **One large quote** (default), **Two side by side** or **List**.

**Quotes** (fixed block) holds the **Quote** blocks. In each:

- **Quote**. A sentence or two. Add your own quotation marks if you want them.
- **Who said it**.
- **Role or publication**. Optional.
- **Product**. Optional. Shown at the end of the quote. With **List**, only its name is shown.

## Scrolling text

A thin strip of short notes: materials, places, shipping.

- **Autoplay**. **Off**: the notes stand still in a centered row. **Slow** (default) or **Fast**: the line moves, with a Pause button. Visitors who ask their device for less motion always see it still.

**Text** (blocks you add; two to six read best)

- **Text**. A few words.
- **Link**. Optional.

**Tip**: for a strip in the accent color, set **Color scheme** to Scheme 7.

## Large text with image

A large heading and a photo standing on one line, for an About or Contact page.

- **Media position**. **Left** or **Right** (default).

**Section header** (fixed block): **Line above the heading** and **Heading**.

**Image** (fixed block)

- **Image**. Shown whole. 1600 x 2000px .jpg recommended.
- **Caption**. A few words under the photo.

Add **Text** and **Button** blocks for more words under the heading.

## FAQ

A list of questions that open to show their answers. You can add it to the home page, product pages and collection pages. For other pages, use [Accordion](./standard#accordion).

- **Width**. **Narrow** (default) or **Page**.
- **Keep one row open at a time**. Off by default.

Add a **Row** block for each question: **Heading**, **Text** and **Open by default**.

On a product page, a product with questions of its own shows those instead. See [Product data](../product-data/#custom-faq).
