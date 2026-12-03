---
title: "Pictures"
description: "Photos and cut-outs in Punchbowl: what each kind does, how the theme shows products at their real size, and the sizes to upload."
---

# Pictures

Punchbowl shows two kinds of product picture.

| | Photo | Cut-out |
| --- | --- | --- |
| **File** | .jpg, or any file when **Product pictures** is set to Photo | .png or .webp |
| **Background** | Any | Transparent |
| **On cards, questions, sets and in the build-up** | A square, cropped in the middle | Stands free on the page, at its real size beside the others |
| **On the product page** | Fills the picture area | Lies on the backdrop, turned a little |
| **In the build-up** | Slides in and stays level | Slides in and tips |

You can mix both. Most stores get the best result when all pictures in one collection are of the same kind.

::: warning White backgrounds
The theme decides by the file's name, not by looking at the picture. A .png or .webp with a white background is treated as a cut-out, so it appears as a white box. Upload it as a .jpg, remove the background, or set **Theme settings > Products > Product pictures** to **Photo**.
:::

## Make good cut-outs

- Photograph every product from the same side, in the same light.
- Remove the background and save as .png or .webp.
- Trim the empty space around the product. The theme uses the whole picture, so empty space makes the product look smaller.
- A soft shadow may stay in the picture. It counts as part of the picture's size.
- Save at 1600px or more on the longest side.

## Show products at their real size {#real-size}

A small jar should look smaller than a tall bottle. Tell the theme how large the picture is in real life:

1. Create the `custom.pack_height` metafield. See [Product data](../product-data/#create-a-definition).
2. On the product, enter the height of everything in the picture, from its top edge to its bottom edge, shadow included. For example `21 cm` or `8.3 in`.

Without this metafield, every cut-out is drawn at one common height.

Use `custom.pack_width` instead when the same thing appears in pictures of different heights. For example, three plants in the same pot: give all three the width of the picture in real life, and the pots come out the same size. When a product has both, the width is used.

| Store | Product | Metafield | Value |
| --- | --- | --- | --- |
| Food | Oil bottle | `custom.pack_height` | 27 cm |
| Food | Jar of salt | `custom.pack_height` | 9 cm |
| Skincare | Lip balm | `custom.pack_height` | 7 cm |
| Yarn | Ball of yarn | `custom.pack_height` | 16 cm |
| Plants | Fern in a 15 cm pot | `custom.pack_width` | 34 cm |
| Plants | Cactus in a 15 cm pot | `custom.pack_width` | 18 cm |

The size is used on product cards, in questions, in product sets and in the build-up. Photos ignore it. In a question, if one cut-out is too wide for its column, all of them shrink together so the sizes stay true.

## Sizes to upload {#image-sizes}

The theme sends each screen a file of a fitting size, and never enlarges a picture beyond its original. Upload the sizes below once.

| Where | Setting | Upload |
| --- | --- | --- |
| Build-up, Closing image | **Image** in the Scene block | 3200 x 1800px .jpg |
| Build-up, Closing image | **Picture on a phone** | 1600 x 2850px .jpg |
| Build-up | **What this step adds** | 1600 x 1600px .png, transparent |
| Build-up | **Pack picture** | .png, transparent, 1600px on the longest side |
| Products | Product media | 1600px or more on the longest side |
| Product page | **Backdrop** in the Pictures block | About 2000 x 2000px .jpg |
| Product set | **Surface** | 2400 x 1600px .jpg |
| Recipes | Featured image of the blog post | 2000px wide or more, .jpg |
| Collections | Collection image | 1600px wide or more, .jpg |
| Brand | **Favicon** | 32 x 32px .png |

Use .jpg for photos. A photo saved as .png can be many times heavier and looks no better.

## Alt text

Write alt text for product media, blog post images and other pictures that show something. In questions, sets and cards the product's name stands beside the picture, so the theme does not read the picture out a second time.
