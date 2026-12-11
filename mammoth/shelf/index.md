---
title: "The Shelf and product images"
description: "How Mammoth shows products on a line, what image sizes and formats to upload, how to prepare transparent PNG cut-outs, and what happens with ordinary photos."
---

# The Shelf and product images

## What the Shelf is

The Shelf is a line that runs across a section. Products stand on it. Under the line, a small label gives the product's name, its variant and its price, the way a label sits under an object in a gallery.

You see it in the Hero, Product showcase, Tabbed collections, Collection mosaic, Numbers, Featured collection and Product recommendations sections, on collection and search pages, on the product page, in the cart, and in the footer.

These settings change it for the whole store, under **Theme settings > Product display**:

- **Line under products**: **Thin** or **Thick**.
- **Small text style**: how names, prices and other small labels look. **Accent font, capitals**, **Accent font** or **Body font**.
- **Show vendor**: adds the vendor to the label under a product. Off by default.
- **Image style**: how images are shown on product cards. See below.

## Three ways an image is shown

The sections that show a row of products have an **Image style** setting: **Product showcase** (in its **Products** block) and **Tabbed collections** (in each **Collection** block). Product cards everywhere else follow **Theme settings > Product display > Image style**: on collection pages, search results, Product recommendations and Featured collection.

| Image style | What you see |
| --- | --- |
| **Cut-outs on a line** (default) | A .png with a transparent background **stands on the line**: the theme finds the lowest solid part of the product and sets it on the line. Any other image is shown whole, with its bottom edge on the line. |
| **Whole image** | Every image is shown whole, with its bottom edge on the line. |
| **Cropped to 4:5** | Every image fills a frame of the same size, cropped around its focal point. |

You do not have to tell the theme which files are cut-outs. It checks them. A .jpg can never be a cut-out, because the format has no transparency.

## Preparing cut-outs

- **Format**: .png with a transparent background.
- **Trim close to the product.** Leave only a few pixels of empty space around it. Wide empty margins make the product look small.
- **Keep the base of the product level** and photograph it straight on or at a slight angle, as it would stand on a table. The lowest visible part of the product rests on the line.
- **Keep the product's own shadow out of the file,** or keep it very faint. A strong shadow under the product is read as its base, and the product then seems to float above the line.
- **Use the same camera height and angle across a collection** so products look like they belong together.
- **Make the first product image the cut-out.** Sections and product cards use the product's first image, or the image of the variant they show.

Many background removal tools export exactly this kind of file. Check the edges at full size before you upload: a rough edge or a halo shows clearly on a dark background.

## Image sizes

Shopify resizes images for each screen, and it never enlarges them. An image that is too small looks soft on large and high-resolution screens. Upload at these sizes or larger.

### Product images

| Use | Recommended |
| --- | --- |
| Product images in general (product cards and product page) | 1600px on the longest side; 2000px is better |
| Hero, product image | 1280 x 1600px |
| Hero, mobile image | 800 x 1000px |
| Footer with large closing, product image | 1600 x 1600px |
| Collection mosaic, large tile | 1280 x 1600px |
| Collection mosaic, collection tile | 960 x 1200px |
| Numbers, product image | 920 x 1150px |
| Specifications, product image | 800 x 1000px |
| Product showcase, image on the last card | 800 x 1000px |
| Collection banner, product on the accent color | 740 x 740px |

All of these look best as a .png with a transparent background.

On the product page, a cut-out is enlarged to fill its space only while the file still has two image pixels for every screen pixel. A product image **1600px or more on its longest side** stays sharp, and 2000px leaves room for large screens.

### Section images

| Section | Image | Recommended |
| --- | --- | --- |
| Image banner | Image | 3200 x 1800px; 3200 x 1370px for the wide image |
| Image banner | Mobile image | 1500 x 1900px |
| Video | Cover image | 2950 x 1660px |
| Before and after | First and second image | 2760 x 1553px, both the same size |
| Shop the set | Image | 2400 x 1030px |
| Shop the set | Mobile image | 1000 x 1250px |
| Product with details | Image | 1440 x 1800px |
| Close-up images | Each image | 1600 x 2000px |
| Large text with image | Image | 1600 x 2000px |
| Blog post highlight | Image | 1000 x 1250px |
| Media with text | Image | 1800 x 2250px |
| Media grid | Each tile | 2000 x 2000px |
| Process steps | Each step | 1600 x 900px |
| Spotlight, and the Image block | Image | 2400 x 1600px |
| Collection list | Each collection | 2000 x 2000px |
| Multi-column | Each column | 1200 x 800px |
| Promo tile (collection page) | Image | 2000 x 1250px |
| Image in the menu (header) | Image | 720 x 480px |
| Press and logos | Logo | 320 x 120px, .png with a transparent background or .svg |

### File format and weight

- Use **.png** for cut-outs and **.jpg** for photos.
- You do not need to make separate small versions. Upload one large file and the theme asks for the right size for each screen.
- Shopify accepts images up to 5000 x 5000px and 20 MB. There is no benefit in going above about 4000px on the longest side.

## What happens with ordinary photos

Nothing breaks. On product cards, a product photographed on a white, gray or lifestyle background is shown whole, at its own shape, with its bottom edge on the line. A landscape photo is therefore lower than a portrait one, and the label sits under it as usual.

What you lose is the effect of a product standing on the line. The Hero, Collection mosaic, Numbers and the footer are designed around a cut-out. If most of your catalog is photos:

- Choose **Cropped to 4:5** as the **Image style** if you want every card the same size.
- Consider making cut-outs for a few key products only: the one in your Hero, the one in your footer, and your best sellers.
- Keep the background of your photos consistent. A mix of white and off-white backgrounds is easy to see in a row.

## Variant images and color swatches

If a product has a color option with swatches set up in the Shopify admin, the label under the product shows a row of swatch dots. Choosing a dot changes the product image in place and updates the price. Up to six values are shown; if there are more, a count links to the product page.

For this to look right, give each color variant its own image, prepared the same way and at the same size as the others.

## Alt text

The theme uses the alt text you set on your images in the Shopify admin. Where a product stands on the line, the product's name is used. Add alt text to section images (banners, close-ups, photos of sets) when you upload them.
