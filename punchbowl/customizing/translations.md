---
title: "Translations and languages"
description: "The languages Punchbowl ships with, how to change its wording, how to translate your own content and lists, right-to-left languages, and the country and language selectors."
---

# Translations and languages

## Languages that come with the theme

The theme's own words, such as "Add to cart", "Skip to the list" and "Got some already? Uncheck it.", come in:

- English
- German
- Spanish
- French
- Italian

If your store uses one of these languages, the right words are used automatically.

## Change the theme's words

1. In the Shopify admin, go to **Online Store**.
2. Open the actions menu beside Punchbowl and choose **Edit default theme content**.
3. Search for the words you want to change, edit them and save.

Words in double braces, such as `{{ count }}`, are filled in by the theme. Keep them.

## Translate your own content

What you write yourself is translated outside the theme: products, blog posts, the text in sections, and metafields.

1. Add the language under **Settings > Languages**.
2. Install Shopify's free **Translate & Adapt** app, or another translation app.
3. Translate your content there.

For a language the theme does not include, translate the theme's words in the same app.

### Lists

Translate each line of `custom.list` and keep the marks `|`, `*`, `=` and `+`. Products are matched by order, so a translated list sells the same products. See [The shopping list](../list/#in-other-languages).

- Teaspoons, tablespoons and cups are only converted when they are written as `tsp`, `tbsp` and `cup`. Grams and milliliters are converted in every language. Other units stay as you typed them, and their numbers grow.
- The words between the two numbers of a range are understood in all five languages, as in `2 bis 3`.
- `(s)` and `(es)` add an s or es. For plurals that are made in another way, write the plural only.

## Right-to-left languages

The layout turns around by itself for languages such as Arabic and Hebrew. **Left** and **Right** in settings swap: an image you put on the left in English is on the right in Arabic. The image in the scrolling scene keeps its direction, because it is an image. Its words and the list turn around.

## Country and language selectors

Customers can choose a country, and with it a currency, and a language.

- In the **Header**, set **Country and language selectors** to Both (default), Country, Language or None.
- In the **Footer**, set **Information shown** to Everything.

A selector is shown only when your store sells in more than one country or language.
