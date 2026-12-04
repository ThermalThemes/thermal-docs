---
title: "Header and footer"
description: "The header, its menus and the desktop menu button, the announcement bar, the footer with its switches, and the back to top button in Punchbowl."
---

# Header and footer

These parts are on every page. In the theme editor they are in the **Header**, **Footer** and **Overlays** groups.

## Header

The header uses words, not icons. The menu is on one side, your logo or store name in the middle, and search, account and cart on the other side. On phones the account is a small drawing beside the cart.

The account button shows when sign-in links are on in **Settings > Customer accounts** in the admin. The links in its panel come from the **Customer account main menu** under **Content > Menus**.

- **Main menu**
- **Desktop menu**: Links (default) or Menu button. See [below](#menu-button).
- **Sticky header**: Always (default), When scrolling up or Never
- **Country and language selectors**: Both (default), Country, Language or None. Each is shown when your store sells in more than one.
- **Color scheme**

When a [Scrolling scene](../scrolling-scene/) or an [Image banner](./signature#image-banner) with a round or square object is the first section of a page, the header has no background until the image has passed.

### Menus

Edit menus in the admin under **Content > Menus**.

- An item without items under it is a link.
- An item with items under it opens a panel with large links. The panel ends with a link to the item itself, such as "All of Shop".
- A third level is listed under its parent.
- A link to a collection or a product has an image standing over it: the first product of the collection, or the product itself. Change the order of the collection to change the image.

On phones and small tablets, "Menu" opens the whole menu over the page, with the account, search, country and language under it.

Keep the top level to three or four short words, so it has room beside the logo. For a longer menu, use the menu button.

### Menu button on large screens {#menu-button}

Set **Desktop menu** to **Menu button**. The word "Menu" takes the place of the links on every screen. It opens the same full-screen menu phones have, with its first level in columns.

### Logo

The logo is under **Theme settings > Brand**. On a dark color scheme the **Inverse logo** is used if you added one.

## Announcement bar

Short messages above the header. It is not on the page at first. Open the Header group, click **Add section** and choose **Announcement bar**.

- **Autoplay**: Off, Slow (default) or Fast. It applies when there are two or more announcements. It pauses while a customer points at the bar, has a pause button, and never runs for customers who ask for reduced motion.
- **Color scheme**
- **Announcement** blocks: **Text** and **Link**

## Search overlay

See [Search](./search).

## Footer

- **Width**: Page or Wide
- **Information shown**
  - **Copyright only**
  - **Policies and payment**: also the policy links and the payment icons
  - **Everything** (default): also the country and language selectors and the "Powered by Shopify" link
- **Show payment icons**. On by default. Not with Copyright only.
- **Show Powered by Shopify**. On by default. Only with Everything.
- **Color scheme**

Blocks:

| Block | Settings |
| --- | --- |
| **Brand** | **Text**; **Information shown**: Logo, With text, or With text and social media icons (default). Without a logo, the store's name is shown. |
| **Menu** | **Heading** and **Footer menu** |
| **Newsletter signup** | **Heading** and **Text** |
| **Follow on Shop** | **Alignment**: Left (default) or Center. Customers sign in with Shop and follow your store in the Shop app. Shown only where Shop offers it: [set up Follow on Shop](https://help.shopify.com/manual/online-store/themes/customizing-themes/follow-on-shop). |
| App blocks and **Custom Liquid** | |

A new installation starts with Newsletter signup, Menu and Brand. Policy links come from **Settings > Policies** in the admin. Social media links come from **Theme settings > Social media**.

To end your pages on a large image, add an [Image banner](./signature#image-banner) as the last section of the page.

## Back to top

A round button that appears after the customer has scrolled down one screen. It is not on the page at first. Open the Overlays group, click **Add section** and choose **Back to top**.

- **Color scheme**

## Cart drawer

See [Cart](./cart).
