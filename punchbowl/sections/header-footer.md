---
title: "Header and footer"
description: "The header, its menus, the announcement bar, the footer and the back to top button in Punchbowl."
---

# Header and footer

These parts are on every page. In the theme editor they are in the **Header**, **Footer** and **Overlays** groups.

## Header

The header uses words, not icons. The menu is on one side, your logo or store name in the middle, and search, account and cart on the other side.

- **Menu**. The main menu by default.
- **Color scheme**
- **Stays in view**: Always (default), When scrolling up or Never
- **Country and language**: Both (default), Country, Language or None. Each is shown when your store sells in more than one.

When a [Build-up](../build-up/) is the first section of a page, the header has no background until the scene has passed.

### Menus

Edit menus in the admin under **Content > Menus**.

- An item without items under it is a link.
- An item with items under it opens a panel with large links. The panel ends with a link to the item itself, such as "All of Shop".
- A third level is listed under its parent.
- A link to a collection or a product has a product standing over it: the first product of the collection, or the product itself. Change the order of the collection to change the picture.

On phones and small tablets, "Menu" opens the whole menu over the page, with the account, search, country and language under it.

Keep the top level to three or four short words, so it has room beside the logo.

### Logo

The logo is under **Theme settings > Brand**. On a dark color scheme the **Inverse logo** is used if you added one.

## Announcement bar

Short messages above the header. It is not on the page at first. Open the Header group, click **Add section** and choose **Announcement bar**.

- **Color scheme**
- **Autoplay**: Off, Slow (default) or Fast. It applies when there are two or more announcements. It pauses while a customer points at the bar, has a pause button, and never runs for customers who ask for reduced motion.
- **Announcement** blocks: **Text** and **Link**

## Search overlay

See [Search](./search).

## Footer

- **Color scheme**
- **Width**: Page or Wide
- **Detail**
  - **Minimal**: the copyright line
  - **Standard**: also policy links and payment icons
  - **Complete**: also the country and language selectors and the "Powered by Shopify" link

Blocks:

| Block | Settings |
| --- | --- |
| **Brand** | **Text**; **Detail**: Minimal shows the logo, Standard also the text, Complete also your social media links |
| **Menu** | **Heading** and **Footer menu** |
| **Newsletter signup** | **Heading** and **Text** |
| **Sign in with Shop** | **Alignment**. Shown only where Shop sign-in is available. |
| App blocks and **Custom Liquid** | |

A new installation starts with a Newsletter signup and a Menu. Policy links come from **Settings > Policies** in the admin.

To end your pages on a large picture, add a [Closing image](./signature#closing-image) as the last section of the page.

## Back to top

A round button that appears after the customer has scrolled down one screen. It is not on the page at first. Open the Overlays group, click **Add section** and choose **Back to top**.

- **Color scheme**

## Cart drawer

See [Cart](./cart).
