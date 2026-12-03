---
title: "Recipe and how-to pages"
description: "Turn blog posts into recipe, routine, pattern or how-to pages in Punchbowl: the template, the heading over the steps, what search engines are told, and where recipes are shown."
---

# Recipe and how-to pages

A recipe in Punchbowl is a blog post with a list. The same page works for a routine, a knitting pattern or a guide to potting a plant. The theme's settings say "Recipe"; your customers only see the words you write.

## Make a recipe page

1. In the Shopify admin, create the metafields for blog posts. You do this once. See [Product data](../product-data/#create-a-definition).
2. Create a blog for your recipes under **Content > Blog posts > Manage blogs**. Call it what it is: Recipes, Routines, Patterns, Guides.
3. Add a blog post.
   - **Title**: the name of the dish, routine or project.
   - **Content**: the steps, as a numbered list. Each number is shown large.
   - **Excerpt**: one or two sentences on why to make it. It stands above the list.
   - **Featured image**: 2000px wide or more.
4. Under **Metafields**, fill in the list, its products, how much it makes and how long it takes. See [The list](../list/).
5. Under **Theme template**, choose **recipe**.
6. Save.

A blog post on the default template is shown as an ordinary article, without its list. To give a whole blog the recipe template, set it on the blog under **Manage blogs**.

## What the page shows

In this order:

1. The picture, with the blog's name, the date, the title, the excerpt and the list beside it
2. The steps
3. Any blocks you add to the section
4. Tags, share links and, if the blog allows them, comments

The template also has a **Recipe list** section under it. Choose a **Blog** there to show more recipes.

## The heading and the type {#steps}

Open a recipe in the theme editor, click **Recipe page** and then the **Steps** block.

- **Heading**: the word over the steps. Leave it empty for "Method", which is translated into the theme's languages.
- **Tell search engines this is**:
  - **A recipe** (default). For food and drink only.
  - **A how-to**. For routines, patterns, repairs and anything else with steps.
  - **An article**. Adds nothing to the ordinary description of the blog post.

| Store | Heading | Tell search engines this is |
| --- | --- | --- |
| Food | Leave it empty, or "Do this" | A recipe |
| Skincare | In this order | A how-to |
| Yarn | The pattern | A how-to |
| Plants | Step by step | A how-to |

For a recipe or a how-to, the theme passes on the title, picture, excerpt, author, date, how much it makes, the list and the steps. It does not decide how a search engine shows the page.

These settings belong to the template, so every blog post on it shares them. If you publish both recipes and how-tos, create a second template: in the theme editor, open the page selector, choose **Blog posts** and create a template based on **recipe**. Then choose it on those posts.

## Where recipes are shown

| Section | What it shows |
| --- | --- |
| [Recipe](../sections/signature#recipe) | One recipe, with its picture and its list |
| [Recipe list](../sections/signature#recipe-list) | The newest recipe large, and the next few beside it |
| [Recipes with this product](../sections/signature#recipes-with-this-product) | On a product page: the recipes whose list sells that product |
| [Build-up](../build-up/) | The list of one recipe at the end |
| [Blog](../sections/standard#blog) | All posts of a blog, nine to a page |

Posts show their time when `custom.time` is filled in.

## Two examples

### Food: baked eggs

- **Excerpt**: One pan, and bread to clean it with.
- `custom.serves`: `2`
- `custom.time`: `20 minutes`
- `custom.list`:

```
1 tbsp | *Olive oil | butter
1 tin(s) | chopped tomatoes
½ tsp | *Chili flakes | a little paprika
4 | egg(s)
```

- **Content**: a numbered list of four steps
- **Steps** block: **Tell search engines this is** A recipe

### Plants: taking cuttings

- **Excerpt**: One plant now, four by summer.
- `custom.serves`: `4 cutting(s)`
- `custom.time`: `10 minutes, then three weeks of waiting`
- `custom.list`:

```
1 | long, healthy stem(s)
=1 | *Plant snips | clean, sharp scissors
1 glass(es) | water
+1 bag(s) | *Potting mix | any mix that drains
```

- **Steps** block: **Heading** "Step by step", **Tell search engines this is** A how-to

Write only what is true for your store. Give safe cooking temperatures, allergens and other warnings yourself. The theme adds none.
