---
title: "Shop by need and product sets"
description: "How to use Shop by need and Product set in Punchbowl: naming the need, choosing products, colors, large text beside a single product, and laying out a set."
---

# Shop by need and product sets

## Shop by need {#shop-by-need}

A **Shop by need** section names one thing a customer needs, or one thing that is wrong. It says why, and shows the products that help. A page usually stacks several, one for each kind of product you sell. Each has its own color.

### Set it up

1. Create a collection with just the products that help. The section shows its first four products, in the collection's own order. Set the order to manual if you want to choose.
2. In the theme editor, add **Shop by need** and choose the **Collection**.
3. Choose a **Color scheme**.
4. Open the **Text** block and fill it in.

| Setting | What to write |
| --- | --- |
| **Heading** | The need or the problem in the customer's words, such as "My skin is tight". Two or three short words. They stay on one line, so a long sentence becomes small. |
| **Text** | Why, in one or two sentences, and how these products help |
| **Answer** | What to do, such as "Add water first" |
| **Small text after the answer** | The kind of product, such as "Serum and cream" |

Each product shows its image, title, the first 110 letters of its description, and an add button with the price. A product with one variant, or with two or three sizes at different prices, is added in one press, and the section names the size it adds. Every other product has a "Choose" link to its page.

A collection with more than four products needs a link to the rest. Add a **Button** block to the section and link it to the collection.

### Examples

| Store | Heading | Text | Answer | Small text after the answer |
| --- | --- | --- | --- | --- |
| Food | It's flat. | Salt brings out what is already there. | Add a pinch | Salt and spice |
| Skincare | It's tight. | Skin that feels tight after washing is usually dry. | Add water, then keep it in | Serum and cream |
| Yarn | It's a first try. | Start with something square. It doesn't have to fit anybody. | Make a cloth | Cotton and needles |
| Plants | It's dark in here. | Most plants want a window. These manage with less. | Pick one of these | Low light plants |

### A single product {#one-product}

When the collection has one product, large text fills the room beside it. **Large text beside a single product** decides where it comes from:

- **From the product** (default): the first three lines of its Uses metafield (`custom.uses`). These say what the product is good for in general.
- **Typed here**: your own lines, in the **Lines** block. Use this when the product's uses don't answer the need. Without any lines, nothing is shown.

### Colors that follow the product {#colors}

Give each kind of product one color and use it everywhere. For a section on the fifth scheme:

1. Choose the fifth scheme as the **Color scheme** of the section.
2. Enter `5` in the `custom.color_scheme` metafield of its products. Their cards and product pages take the color.
3. Enter `5` in the `custom.color_scheme` metafield of the collection. The top of its page takes the color.

Stack the sections without other sections between them. They meet edge to edge.

## Product set {#product-set}

A **Product set** lays several products out on one surface, with the set's name in large type and one price.

The set has to be a product of its own in your store, with its own price and stock. The section does not add up the prices of the things in it, and it does not take stock from them. If the stock has to follow the single products, use a bundles app.

### Set it up

1. Create the product for the set in the Shopify admin.
2. In the theme editor, add **Product set** and choose it under **The set**.
3. Open the **Products on a background** block and choose a **Background image**: cloth, wood or stone, photographed from above, 2400 x 1600px. Without one, the products lie on the section's color.
4. Inside that block, add two to five **Product in the set** blocks. Choose a **Product** for each. Each one links to its product. **Image** replaces the product's own image, for example with one that shows it lying down. A sixth product is not shown.
5. Open the **Text** block. Write a **Heading** and a **Text**, or leave both empty to use the title and description of the set's product.

How the products lie follows from how many there are. Photos are shown smaller than cut-outs when there are three or more, so they stay clear of the text. Cut-outs are shown at their real size if you filled in `custom.pack_height`. See [Images](../pictures/#real-size).

### Examples

| Store | The set | Products in the set |
| --- | --- | --- |
| Food | A starter box | Salt, olive oil, hot sauce, chili crisp |
| Skincare | A first routine | Cleanser, serum, cream |
| Yarn | A first kit | Cotton, needles, a tin of small tools |
| Plants | A first plant | Plant, pot, potting mix |

### Where else to show a set

- In Shop by need: put the set's product in the collection.
- On the product page of the set: use `custom.facts` for what is in the box. See [Product data](../product-data/#facts).
- In collections: if the set's first image is much wider than it is tall, its card takes two places in the grid. This applies with 3 or 4 **Products per row**. A wide photo does the same only when **Photo shape** is Original.
