---
title: "Collection and filtering"
description: "Collection pages in Mammoth: the Collection banner, the products, filtering, sorting, pagination and promo tiles."
---

# Collection and filtering

When you install Mammoth, a collection page has three sections: **Collection banner**, **Collection products** and [Blog post highlight](./signature#blog-post-highlight). You can remove the last one, or replace it with others.

## Collection banner

The collection's title, description and number of products at the top of the page.

- **Layout**.
  - **Collection image** (default): the collection's image, with its title and description under it. A collection without an image shows its name and description only.
  - **Name and description only**.
  - **Product on the accent color**: the accent color as the background, with one product standing on the line.
- **Height**. **Small** (default) or **Medium**. Not used with **Name and description only**.
- **Color scheme**. Default: Scheme 1. Not used with **Product on the accent color**, which takes the **Accent color scheme** from theme settings.

**Banner** (fixed block)

- **Product**. Used with **Product on the accent color**. Without one, the collection's first product is shown. 740 x 740px .png recommended, with a transparent background.

The collection's image, title and description are set on the collection in the Shopify admin. If you remove the banner, the Collection products section shows the title and description itself.

## Collection products

The products, with the filters, the number of products and the sort control above them.

- **Enable filtering**. On by default.
- **Show filters beside the grid**. Off by default. On large screens the filters stay open beside the products. Elsewhere, and when this is off, a **Filters** button opens them.
- **Enable sorting**. On by default.
- **Products per row**. **3**, **4** (default) or **5**. On large screens. Phones show 2, and 3 fit beside open filters.
- **Products per page**. **12**, **24** (default), **36** or **48**.
- **Pagination**. **Pages** (default) or **Load more button**.
- **Color scheme**. Default: Scheme 1.

Each product card shows the image on the line, then the name, variant, optional line of facts, color swatches and price, and an add button. These settings are for the whole store, under **Theme settings**:

- **Product display > Image style** and **Show vendor**.
- **Buying > Show an add button on product cards**.

See [The Shelf and product images](../shelf/) and [Theme settings](../customizing/#product-display).

### Filtering

Filters are created in the Shopify **Search & Discovery** app, not in the theme. Install it from the Shopify App Store, open **Filters**, and add the filters you want: availability, price, product type, vendor, product options such as color and size, and metafields.

The theme shows every filter type Shopify offers:

- **Lists** of values with checkboxes, including color swatches and images where you set them up.
- **Price** as a from and to range.
- **Yes or no** filters.

Active filters show above the products and can be removed one by one, or all at once. The products update without reloading the page, and the number of products updates with them.

If no filters show, check that the collection has products with the values you are filtering by, and that the filters are added in Search & Discovery.

### Sorting

Customers can sort by the options Shopify provides: featured, best selling, alphabetical, price and date. The collection's default sort order is set on the collection in the Shopify admin.

### Promo tiles

You can place tiles among the products that point to something else. In **Collection products**, click **Add block** and choose **Promo tile**.

- **Image**. Optional. Without one, the heading is on the accent color. 2000 x 1250px .jpg recommended.
- **Heading**, **Text** and **Link**.
- **Row**. **First row**, **Second row** (default), **Third row** or **Fourth row**. In rows 1 and 3 the tile starts the row; in rows 2 and 4 it ends the row. With few products it moves up.
- **Tile size**. **Wide** (default) takes two columns. **Feature** also takes two rows on tablets and larger screens.

Tiles show on the first page only, and not while a filter is on. They show on every collection that uses the template. To show a tile on one collection only, create a separate collection template for it.

You can also add app blocks and Custom Liquid blocks. They show below the products.

## Tips

- **Large catalogs**: set **Products per row** to 5 and turn on **Show filters beside the grid**.
- **Small catalogs**: set **Products per row** to 3, and consider turning filtering off if a collection has only a handful of products.
- **Order**: set a collection to manual sorting in the admin to control which products come first.

## Not included

Mammoth does not include infinite scroll or quick view. **Load more button** adds the next page of products without leaving the page.
