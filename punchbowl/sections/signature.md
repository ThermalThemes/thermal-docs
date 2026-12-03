---
title: "Punchbowl sections"
description: "Settings of Punchbowl's own sections: Build-up, Shop by question, Product set, Recipe, Recipe list, Recipes with this product, Large text list, Product facts, Details list and Closing image."
---

# Punchbowl sections

## Build-up

The opening. See the full guide: [The build-up](../build-up/).

- **Color scheme**
- Fixed blocks: **Scene** (with up to four **Step** blocks), **Opening words** and **List**

## Shop by question

One problem and the products that help. See the full guide: [Questions and product sets](../questions/).

- **Collection**. The first four products are shown.
- **Large lines beside one product**: Product (default) or Blocks
- **Color scheme**
- Fixed blocks: **Words**, and **Lines** when the setting above is Blocks and the question has one product

## Product set

Products laid out on one surface. See the full guide: [Product set](../questions/#product-set).

- **The set**. A product that is the whole set, with its own price.
- **Color scheme**
- Fixed blocks: **Surface** (with up to five **Thing in the set** blocks) and **Words**

## Recipe {#recipe}

One recipe: its picture on one side, its title and list on the other. The products can be bought from here.

- **Recipe**. A blog post with a list. See [The list](../list/#metafields).
- **Detail**
  - **Minimal**: the title and the list
  - **Standard** (default): the excerpt too
  - **Complete**: the steps too, under the list
- **Media position**: Start (default) or End
- **Color scheme**
- Fixed block: **List**, for a note under the button

Without a recipe, the section shows the lines of its List block, without a picture. Choose a recipe to get both.

**Examples.** A food store shows the dish of the month with Complete. A yarn store shows its simplest pattern with Standard. A plant store shows how to repot.

## Recipe list {#recipe-list}

The newest post of a blog as a large picture, and the next few as a short list beside it. It works for any blog, also for posts without a list.

- **Blog**
- **Density**: how many posts are shown in all. Roomy 3, Standard (default) 4, Compact 5.
- **Color scheme**
- Fixed block: **Section header**

Each post shows its title, its excerpt and its `custom.time`. The words of the large one stand on the **Overlay color scheme** from the theme settings.

## Recipes with this product {#recipes-with-this-product}

For product pages. It looks through the newest 50 posts of a blog and shows up to four whose list sells the product on the page. When there is only one, its whole list is shown and can be bought.

- **Blog**
- **Color scheme**
- Fixed block: **Section header**

When no post uses the product, customers don't see the section. You can leave it on the template for all products.

It looks at `custom.list_products`. A product that is only named in the text of a list is not found.

## Large text list {#large-text-list}

A small heading and a few very large lines.

- **Source**
  - **Product** (default): the lines of the product's `custom.uses` metafield, up to five. On product pages only.
  - **Blocks**: your own lines. Use this on every other page.
- **Color scheme**
- Fixed blocks: **Section header** and **Lines**

Each **Line** block has a **Text**, a **Link** and an **Aside**: a few small words after the line, such as a time or a price.

With **Source** on Product, a product without uses shows customers no section. In the theme editor you see the blocks instead, so you can select them.

## Product facts {#product-facts}

A picture and a list of facts.

- **Source**
  - **Product** (default): the product's `custom.facts` metafield. On product pages only.
  - **Blocks**: your own facts
- **Color scheme**
- Fixed blocks: **Picture**, **Section header** and **List**

**Picture** has one setting, **Image**. Left empty on a product page, the product's second picture is used. **List** holds **Row** blocks, each with **Heading**, **Text** and **Aside**.

With **Source** on Product, a product without facts shows customers no section.

## Details list {#details-list}

A statement on one side and a short list on the other: opening hours, what is in stock this month, where things come from.

- **Color scheme**
- Fixed blocks: **Section header** for the statement, and **List**

**List** has a **Heading** and **Row** blocks. Each **Row** has a **Heading** (the name), a **Text** and an **Aside** at the end of the line.

| Store | Heading | Text | Aside |
| --- | --- | --- | --- |
| Food | Olive oil | Pressed in October | 400 tins |
| Yarn | Saturday | Open table, bring your knitting | 10 to 4 |
| Plants | Ferns | Back in stock | March |

## Closing image {#closing-image}

A picture as large as the screen, with a heading tucked behind what is in the middle of it.

- **Color scheme**
- Fixed block: **Scene**, with the same settings as in the [Build-up](../build-up/#scene)

Steps are not shown in this section. Choose the same **Shape of the object** as in the Build-up if you use the same picture.
