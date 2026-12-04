---
title: "Images"
description: "Photos and cut-outs in Punchbowl: what each kind does, how the theme shows products at their real size, and the sizes to upload."
---

# Images

Punchbowl shows two kinds of product image.

| | Photo | Cut-out |
| --- | --- | --- |
| **File** | .jpg, or any file when **Product images** is set to Photos | .png or .webp |
| **Background** | Any | Transparent |
| **On cards, in sections and in the scrolling scene** | In the **Photo shape** from the theme settings: Square (1:1), Portrait (4:5) or Original | Stands free on the page, at its real size beside the others |
| **On the product page** | Fills the image area | Lies on the **Background image**, turned a little |
| **In the scrolling scene** | Slides in and stays level | Slides in and tips |

You can mix both. Most stores get the best result when all images in one collection are of the same kind.

::: warning White backgrounds
The theme decides by the file's name, not by looking at the image. A .png or .webp with a white background is treated as a cut-out, so it appears as a white box. Upload it as a .jpg, remove the background, or set **Theme settings > Products > Product images** to **Photos**.
:::

## Make good cut-outs

- Photograph every product from the same side, in the same light.
- Remove the background and save as .png or .webp.
- Trim the empty space around the product. The theme uses the whole image, so empty space makes the product look smaller.
- A soft shadow may stay in the image. It counts as part of the image's size.
- Save at 1600px or more on the longest side.

## Show products at their real size {#real-size}

A small jar should look smaller than a tall bottle. Tell the theme how large the image is in real life:

1. Create the Pack height metafield (`custom.pack_height`). See [Product data](../product-data/#create-a-definition).
2. On the product, enter the height of everything in the image, from its top edge to its bottom edge, shadow included. For example `21 cm` or `8.3 in`.

Without this metafield, every cut-out is drawn at one common height.

Use Pack width (`custom.pack_width`) instead when the same thing appears in images of different heights. For example, three plants in the same pot: give all three the width of the image in real life, and the pots come out the same size. When a product has both, the width is used.

| Store | Product | Metafield | Value |
| --- | --- | --- | --- |
| Food | Oil bottle | `custom.pack_height` | 27 cm |
| Food | Jar of salt | `custom.pack_height` | 9 cm |
| Skincare | Lip balm | `custom.pack_height` | 7 cm |
| Yarn | Ball of yarn | `custom.pack_height` | 16 cm |
| Plants | Fern in a 15 cm pot | `custom.pack_width` | 34 cm |
| Plants | Cactus in a 15 cm pot | `custom.pack_width` | 18 cm |

The size is used on product cards, in Shop by need, in product sets and in the scrolling scene. Photos ignore it. In Shop by need, if one cut-out is too wide for its column, all of them shrink together so the sizes stay true.

## Sizes to upload {#image-sizes}

The theme sends each screen a file of a fitting size, and never enlarges an image beyond its original. Upload the sizes below once.

| Where | Setting | Upload |
| --- | --- | --- |
| Scrolling scene, Image banner | **Image** | 3200 x 1800px .jpg |
| Scrolling scene, Image banner | **Mobile image** | 1600 x 2850px .jpg |
| Scrolling scene | **Image added in this step** | 1600 x 1600px .png, transparent |
| Scrolling scene | **Product image** | .png, transparent, 1600px on the longest side |
| Products | Product media | 1600px or more on the longest side |
| Product page | **Background image** in the Product media block | About 2000 x 2000px .jpg |
| Product set | **Background image** | 2400 x 1600px .jpg |
| Recipes and how-tos | Featured image of the blog post | 2000px wide or more, .jpg |
| Recipe or how-to | **Image** | 2000 x 2000px .jpg |
| Quotes | **Image**: a face or a logo | 480 x 480px .png, transparent for a logo |
| Video | **Cover image** | 2400 x 1350px .jpg |
| Collections | Collection image | 1600px wide or more, .jpg |
| Brand | **Favicon** | 32 x 32px .png |

Use .jpg for photos. A photo saved as .png can be many times heavier and looks no better.

## Make the images for a scene or banner {#scene}

The opening image of a [Scrolling scene](../scrolling-scene/), and an [Image banner](../sections/signature#image-banner) with a heading behind an object, need the same photo:

1. Put the object on a plain surface: a plate on a cloth, a pot on a table, a ball of yarn on a colored sheet.
2. Photograph it from straight above.
3. Crop the photo to 3200 x 1800px. Keep the object in the middle, with a little space above and below it. About five sixths of the height is right.
4. For phones, crop or photograph a tall version, 1600 x 2850px. Keep the object in the middle, nearly as wide as the photo.

To show things being added, you also need a transparent image for each step. See [Step images](../scrolling-scene/#step-images).

Any other photo works too. Set **Shape of the object** to **Whole picture**, and the heading stands on the photo.

## Focal points

Where a photo is cropped, the theme keeps its focal point in view. Set it on the image, in the theme editor or under **Content > Files**. An object behind a heading stays in the middle of the screen whatever its focal point is.

## Alt text

Write alt text for product media, blog post images and other images that show something. In Shop by need, sets and cards the product's name stands beside the image, so the theme does not read the image out a second time.
