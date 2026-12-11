---
title: "Color schemes"
description: "How Mammoth's seven color schemes work, where each one is used, and how to change the accent color safely."
---

# Color schemes

Mammoth keeps the page in two tones, dark and light, and adds one accent color. Your products supply the rest of the color.

## How it works

A color scheme is a set of colors that belong together. There are seven, under **Theme settings > Colors**. Each has eight colors: **Background**, **Text**, **Button**, **Button label**, **Accent**, **Text on accent**, **Secondary button** and **Secondary button label**.

Each section has a **Color scheme** setting, the last one in its list. The scheme you pick is the one you see. No other setting changes it.

A few places take their scheme from theme settings instead:

| Theme setting | Used for |
| --- | --- |
| **Default color scheme** (under Colors) | The cart drawer, ordinary pages and other places without a color scheme of their own |
| **Overlay color scheme** (under Colors) | Text over an image, the header while it is transparent, the menu on phones, and the image side of the password page |
| **Accent color scheme** (under Heading proportions, accent and motion) | The large tile in Collection mosaic, promo tiles without an image, and the collection banner's **Product on the accent color** layout |

## The seven schemes

These are the colors of the Mammoth preset.

| Scheme | Mammoth preset | A new section starts with it |
| --- | --- | --- |
| Scheme 1 | Warm off-white | All sections not named below |
| Scheme 2 | A slightly deeper off-white | Product with details, Specifications, Close-up images |
| Scheme 3 | Near-black | Hero, Numbers, Video, Footer with large closing |
| Scheme 4 | A slightly lighter dark | None |
| Scheme 5 | Lighter again | Shop the set, Before and after |
| Scheme 6 | White | None |
| Scheme 7 | The accent color: warm rust | Large text |

## Making the store darker or lighter

There is no single switch. Two ways work:

- **Change the sections.** Pick another **Color scheme** in the sections you want darker or lighter. Set **Default color scheme** to match, so the cart drawer and ordinary pages follow.
- **Change the schemes.** Edit the colors of Scheme 1 and Scheme 3 themselves. Every section that uses them changes with them.

Put sections with the same scheme next to each other when they belong together: the space between them is then smaller. Use Scheme 7 for one section in view at a time. Two accent-colored sections in a row are hard to tell apart.

### The header over a Hero

The transparent header takes its colors from the **Overlay color scheme**. It is transparent only over a Hero that is as dark or as light as that scheme. If you give the Hero a light color scheme, set the **Overlay color scheme** to a light one too, or the header stays solid. The Overlay color scheme is also used for text over images.

## Changing the accent color

The accent color shows in small details, and as the background of every section that uses Scheme 7.

Each scheme holds its own accent, and it is not the same value in each. On a dark background the accent is a lighter shade of the same color; on a light background, a darker one. This keeps accent-colored text easy to read everywhere.

To change it:

1. Set your accent color as the **Background** of Scheme 7. Set Scheme 7's **Text** to white or near-black, whichever is easier to read on it. Use the accent color for its **Button label**, **Text on accent** and **Secondary button** too.
2. In Schemes 1, 2 and 6 (the light ones), set **Accent** to your color, or a slightly darker shade of it if your color is light.
3. In Schemes 3, 4 and 5 (the dark ones), set **Accent** to your color, or a slightly lighter shade of it if your color is dark.
4. Check the result with a contrast checker. Aim for a contrast ratio of at least 4.5:1 between each scheme's **Accent** and its **Background**, and between **Text** and **Background**.

Change every scheme together. One scheme with a different accent looks like a mistake.

## Changing the light and dark colors

You can change the background and text of any scheme. Keep text easy to read: aim for a contrast ratio of at least 4.5:1 between **Text** and **Background**, and between **Button label** and **Button**.

## Sale, success and error colors

**Sale**, **Success** and **Error**, each with a text color, are set once under **Theme settings > Colors** and are the same in every section. The Sale badge on the product page uses the Sale colors.
