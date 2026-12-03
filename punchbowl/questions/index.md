---
title: "Questions and product sets"
description: "How to use Shop by question and Product set in Punchbowl: writing the question, choosing products, colors, large lines beside one product, and laying out a set."
---

# Questions and product sets

## Shop by question

A **Shop by question** section names one problem, says why it happens, and shows the products that help. A page usually stacks several, one for each kind of product you sell. Each has its own color.

### Set it up

1. Create a collection for the question in the Shopify admin. The section shows its first four products, in the collection's own order. Set the order to manual if you want to choose.
2. In the theme editor, add **Shop by question** and choose the **Collection**.
3. Choose a **Color scheme**.
4. Open the **Words** block and fill it in.

| Setting | What to write |
| --- | --- |
| **What is wrong** | The problem in the customer's words. Two or three short words. They stay on one line, so a long sentence becomes small. |
| **Why it happens** | One or two sentences, and how these products help |
| **What to do** | A short instruction |
| **Kind of product** | What the customer is looking at |

Each product shows its picture, title, the first 110 letters of its description, and an add button with the price. A product with one option, such as size, also shows the version the button adds. A product with two or more options has a link to its page instead.

A collection with more than four products needs a link to the rest. Add a **Button** block to the section and link it to the collection.

### Examples

| Store | What is wrong | Why it happens | What to do | Kind of product |
| --- | --- | --- | --- | --- |
| Food | It's flat. | Salt brings out what is already there. | Add a pinch | Salt and spice |
| Skincare | It's tight. | Skin that feels tight after washing is usually dry. | Add water, then keep it in | Serum and cream |
| Yarn | It's a first try. | Start with something square. It doesn't have to fit anybody. | Make a cloth | Cotton and needles |
| Plants | It's dark in here. | Most plants want a window. These manage with less. | Pick one of these | Low light plants |

### One product

With one product, large lines fill the room beside it. **Large lines beside one product** decides where they come from:

- **Product** (default): the first three lines of the product's `custom.uses` metafield. These say what the product is good for in general.
- **Blocks**: your own lines, in the **Lines** block. Use this when the product's uses don't answer the question. Remove the lines to show none.

### Colors that follow the product {#colors}

Give each kind of product one color and use it everywhere. For a question on Scheme 5:

1. Choose **Scheme 5** as the **Color scheme** of the question.
2. Enter `scheme-5` in the `custom.color_scheme` metafield of its products. Their cards and product pages take the color.
3. Enter `scheme-5` in the `custom.color_scheme` metafield of the collection. The top of its page takes the color.

Stack the questions without other sections between them. They meet edge to edge.

## Product set {#product-set}

A **Product set** lays several products out on one surface, with the set's name in large type and one price.

The set has to be a product of its own in your store, with its own price and stock. The section does not add up the prices of the things in it, and it does not take stock from them. For stock that follows the single products, use a bundles app.

### Set it up

1. Create the product for the set in the Shopify admin.
2. In the theme editor, add **Product set** and choose it under **The set**.
3. Open the **Surface** block and choose a **Surface** picture: cloth, wood or stone, seen from above, 2400 x 1600px. Without one, the things lie on the section's color.
4. Inside the Surface block, add two to five **Thing in the set** blocks. Choose a **Product** for each. Each thing links to its product. **Image** replaces the product's picture, for example with one that shows it lying down.
5. Open the **Words** block. Write a **Heading** and a **Text**, or empty both to use the title and description of the set's product. Leave **Product** in this block as it is.

How the things lie follows from how many there are. Cut-outs are shown at their real size if you filled in `custom.pack_height`. See [Pictures](../pictures/#real-size).

### Examples

| Store | The set | Things in the set |
| --- | --- | --- |
| Food | A starter box | Salt, olive oil, hot sauce, chili crisp |
| Skincare | A first routine | Cleanser, serum, cream |
| Yarn | A first kit | Cotton, needles, a tin of small tools |
| Plants | A first plant | Plant, pot, potting mix |

### Where else to show a set

- In a question: put the set's product in the collection.
- On the product page of the set: use `custom.facts` for what is in the box. See [Product data](../product-data/#facts).
- In collections: if the set's first picture is much wider than it is tall, its card takes two places in the grid. This applies to the Roomy and Standard densities.
