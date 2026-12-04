---
title: "Header and footer"
description: "The header, announcement bar, search overlay, two kinds of footer, and back to top button in Mammoth."
---

# Header and footer

The header and footer show on every page. In the theme editor they are the **Header** group at the top of the section list and the **Footer** group at the bottom. The **Overlays** group holds the cart drawer and the back to top button.

## Header

The logo, the main menu, and search, account and cart.

- **Main menu**. Default: Main menu.
- **Sticky header**.
  - **Always** (default): the header stays at the top as the customer scrolls.
  - **When scrolling up**: it hides when scrolling down and returns when scrolling up.
  - **Never**: it scrolls away with the page.
- **Transparent header**.
  - **On every page that starts with the hero** (default): the header is see-through over a Hero at the top of the page, and turns solid on scroll.
  - **On the home page only**.
  - **Never**.
- **Country and language selectors**. **Country and language** (default), **Country only**, **Language only** or **None**. Each shows when your store sells in more than one.
- **Color scheme**. Default: Scheme 1.

**When the header is not transparent**: it needs a Hero as the first section of the page, and the Hero must be as dark or as light as the **Overlay color scheme** in theme settings. See [The header over a Hero](../customizing/color#the-header-over-a-hero).

### Menus

Menus are edited in the Shopify admin under **Content > Menus**.

- A menu item with items under it opens a list.
- A menu item with two levels under it opens a wide panel with its links in columns.
- A third-level link to a collection with an image shows that image above its name, on large screens. Turn this off under **Theme settings > Product display > Show collection images in the menu**.
- On phones and small tablets, a **Menu** button opens the menu. It also holds the account link and the country and language selectors, and uses the **Overlay color scheme**.

Search, account and cart are in the header on every screen. Account shows when customer accounts are turned on in your store.

### Image in the menu

Add an **Image in the menu** block to the Header to show an image and text beside a menu item's links. It shows on large screens.

- **Main menu item**. Type the item's name as it is in your main menu, such as Shop. The item must have links under it.
- **Image**. Optional. 720 x 480px .jpg recommended.
- **Heading**, **Text** and **Link**.
- **Button label**. Shown when there is a link. Without a label it says Shop now.

If you rename the menu item, update the block.

### Logo

The logo is set under **Theme settings > Brand**. Where the header is dark, the **Inverse logo** is used if you added one.

## Announcement bar

A thin bar for short messages. Add it from **Add section** in the Header group.

- **Autoplay**. **Off**, **Slow** (default) or **Fast**. With two or more announcements. Autoplay pauses while a visitor points at or tabs into the bar, has a pause button, and never runs for visitors who ask their device to reduce motion.
- **Color scheme**. Default: Scheme 1.

**Announcement** blocks: **Text** and **Link**.

## Search overlay

See [Search](./search).

## Footer with large closing

The footer the theme installs with. At the top is one last large moment: your store's name or a short line, with a product or photo beside it. Under it are a newsletter signup, your links, your social media links, and the legal line.

- **Closing layout**.
  - **Store name and product** (default): your store's name as large as it fits, beside one product.
  - **One short line and product**: one short line, with the product beside it.
  - **Newsletter and image**: the newsletter heading large, with a photo.
- **Footer layout**.
  - **One row** (default): the store name, links and legal line in one row.
  - **Large links in columns**.
  - **Columns above the closing**: the links in columns at the top of the footer.
- **Footer menu**. Default: Footer menu. With **Columns above the closing**, an item that has items under it becomes a column. In the other layouts, the items under it are listed in its place.
- **Show newsletter signup**. On by default. **Newsletter and image** always has a signup.
- **Show country and language selectors**. On by default. Each shows when your store sells in more than one.
- **Show policy links**. On by default.
- **Show payment icons**. On by default.
- **Show Powered by Shopify**. On by default.
- **Color scheme**. Default: Scheme 3.

The copyright line always shows.

**Closing** (fixed block; it shows only the settings your layout uses)

- **Word**. With **Store name and product**. Without one, your store's name is shown.
- **Line**. With **One short line and product**. One short line that closes the page.
- **Newsletter heading**. With **Newsletter and image**, or with **Store name and product** and **Columns above the closing**.
- **Text**. A sentence under the line or the newsletter heading.
- **Image**. Without one, the product's image is used. 1600 x 1600px .png recommended, with a transparent background. For **Newsletter and image**, use a photo.
- **Product**. The image links to it.

You can also add **Text**, **Follow on Shop**, app and Custom Liquid blocks. Follow on Shop shows only on stores where it is set up with Shopify.

**Tips**

- A short store name works best with **Store name and product**. For a long name, type a shorter **Word**, or use **One short line and product**.
- Policy links come from **Settings > Policies** in your Shopify admin. A policy with no content is not listed.
- Social media links come from **Theme settings > Social media**.

## Footer

An ordinary footer, to use in place of the Footer with large closing. Add it from **Add section** in the Footer group, and remove the other one.

- **Width**. **Page** (default) or **Wide**.
- **Information shown**. **Copyright only**, **Policies and payment** or **Everything** (default). Everything adds the country and language selectors and the Powered by Shopify link.
- **Show payment icons**. On by default. Not used with **Copyright only**.
- **Show Powered by Shopify**. On by default. Shown with **Everything**.
- **Color scheme**. Default: Scheme 1.

Blocks:

- **Brand**. **Text** and **Information shown**: **Logo**, **With text** or **With text and social media icons** (default). Without a logo, the store name is shown. Links come from **Theme settings > Social media**.
- **Footer menu**. **Heading** and **Footer menu**.
- **Newsletter signup**. **Heading** and **Text**.
- **Follow on Shop**. **Alignment**: **Left** or **Center**.
- App blocks and Custom Liquid blocks.

## Back to top

A button that takes the customer to the top of a long page. It shows once they have scrolled down a screen. Add it from **Add section** in the Overlays group.

- **Color scheme**. Default: Scheme 1.

## Cart drawer

See [Cart](./cart).
