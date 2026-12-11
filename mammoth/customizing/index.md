---
title: "Theme settings"
description: "Every setting for the whole store in Mammoth, by the name you see in the theme editor."
---

# Theme settings

Theme settings apply to the whole store. Open the theme editor and click **Theme settings** in the left bar. The groups below are in the order they appear.

## Brand

- **Logo**. Your main logo, shown in the header. A .png with a transparent background is recommended, three times as wide as the logo width.
- **Inverse logo**. A light version of your logo, shown where the background is dark. Without it, the main logo is used.
- **Logo width**. 50 to 300px, default 120px. The header never grows with its logo, so a square or tall logo stops at the height of the bar.
- **Favicon**. The icon in the browser tab. 32 x 32px .png recommended.

## Colors

- **Schemes**. Seven color schemes. Each has a **Background**, **Text**, **Button**, **Button label**, **Accent**, **Text on accent**, **Secondary button** and **Secondary button label** color. See [Color schemes](./color).
- **Default color scheme**. Used for the cart drawer and for pages without sections. Every section has a color scheme of its own. Default: Scheme 1.
- **Overlay color scheme**. Used for text over an image, for the header while it is transparent, for the menu on phones, and on the password page. Default: Scheme 3.
- **Sale** and **Text on sale**. The colors of the Sale badge.
- **Success** and **Text on success**. Confirmation messages, such as after a form is sent.
- **Error** and **Text on error**. Error messages.

## Typography

- **Heading font**. Large headings and section headings.
- **Body font**. Running text, buttons and form fields.
- **Accent font**. Subheadings, menus and small labels.
- **Text size**. **Small**, **Standard** (default) or **Large**. Changes body text and section headings. Page titles, buttons and small labels keep their size.

See [Typography](./typography).

## Layout

- **Page width**. **Compact**, **Standard** (default) or **Spacious**. The widest the content grows on large screens. The Mammoth preset uses Spacious.
- **Section spacing**. **Compact**, **Standard** (default) or **Generous**. The space between sections. Neighboring sections that share a color scheme sit closer together. The Mammoth preset uses Generous.

## Blog posts

- **Show date**. On by default.
- **Show author**. On by default.

Turn one off to hide it on every blog post and post card in the store.

## Cart

- **Cart type**. **Drawer** (default) or **Page**. See [Cart](../sections/cart).
- **Empty cart link**. Where the button in an empty cart leads. Your full catalog is used when this is empty.
- **Show order note**. On by default. Customers can leave a note with their order, in the cart drawer and on the cart page.
- **Show free shipping bar**. Off by default. A bar in the cart that says how much more to add for free shipping.
- **Free shipping minimum**. Shows when the bar is on. Type the amount in your store's currency, without a symbol, and match it to your shipping rates. The bar shows only to customers who pay in that currency.

## Social media

Links for **Facebook**, **Instagram**, **TikTok**, **YouTube**, **X**, **Pinterest**, **Snapchat**, **LinkedIn**, **Tumblr**, **Vimeo**, **Threads** and **WhatsApp**. Paste the full address of each account. For WhatsApp, use the link that starts a chat with you. Only the accounts you fill in are shown.

The links show in the Footer with large closing section, in the Footer section's **Brand** block, and on the password page.

## Currency

- **Show currency codes**. Off by default. When on, prices show the currency code, as in $48.00 USD. Useful if you sell in several currencies.

## Heading proportions, accent and motion

- **Heading proportions**. **For serif fonts** (default), **For bold sans serif fonts** or **For sans serif fonts**. Sets the size and spacing of large headings to suit the kind of heading font you use. It does not change the font: choose that under **Typography**.
- **Accent color scheme**. Used for the large tile in Collection mosaic, for promo tiles without an image, and in the collection banner's **Product on the accent color** layout. Default: Scheme 7.
- **Animations**. **On** (default) or **Off**. With Off, sections and products appear without movement, and the Announcement bar, Scrolling text and videos do not start by themselves. Visitors who ask their device for less motion never see animations.

See [Color schemes](./color) and [Typography](./typography).

## Product display

- **Line under products**. **Thin** (default) or **Thick**. The line every product stands on.
- **Small text style**. **Accent font, capitals** (default), **Accent font** or **Body font**. Product names and prices, subheadings, menus and other small labels.
- **Show vendor**. Off by default. Adds the vendor to the label under a product.
- **Image style**. **Cut-outs on a line** (default), **Whole image** or **Cropped to 4:5**. How images are shown on product cards. If your products are photographed, such as clothing on people or products in rooms, choose **Cropped to 4:5**: every card then has the same frame, cropped at the image's focal point.
- **Move the product between pages**. On by default. When a customer opens a product, its image moves to its place on the product page. Browsers that cannot do this load the page as usual. Hidden when **Animations** is Off.
- **Show collection images in the menu**. On by default. On large screens, a third-level menu link to a collection shows that collection's image above its name.

To add a line of facts under a product, such as its material and size, fill in its Spec metafield. See [Product data](../product-data/#custom-spec).

More about images: [The Shelf and product images](../shelf/).

## Buying

- **Show an add button on product cards**. On by default. Customers can add a product to the cart from a collection, search results, Featured collection or Product recommendations. A product with options to choose, such as a size, shows **Choose** instead and opens its page.
- **Show a buying bar on product pages**. On by default. Once the add to cart button has scrolled out of view, a bar with the name, price and **Add to cart** shows at the bottom of the screen.

## Settings that are not in the theme

Some things customers see are managed elsewhere in Shopify:

- **Filters** on collection and search pages: the **Search & Discovery** app.
- **Color swatches**: on the product option, in the product admin.
- **Menus**: **Content > Menus**.
- **Policies** linked in the footer: **Settings > Policies**.
- **Countries, currencies and languages**: **Settings > Markets** and **Settings > Languages**.
- **Checkout** appearance: **Settings > Checkout**.
