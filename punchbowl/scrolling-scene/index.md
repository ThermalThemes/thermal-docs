---
title: "The scrolling scene"
description: "How the Scrolling scene section works: the images it needs, steps and how they arrive, pouring, what a phone and reduced motion show, and four worked examples."
---

# The scrolling scene

The **Scrolling scene** section is the opening of the home page. It shows one thing from above: a plate, a bathroom tile, a ball of yarn, a pot. The page stays in place while the customer scrolls. In each step a product comes in, does its work and makes way, and the words say what it did. At the end the list of what went in appears, with prices and one button.

You can use the section on any page that accepts sections. It works best as the first section.

## What you need

There is no mode to choose. The section does what your images allow.

| You have | What customers see |
| --- | --- |
| One ordinary photo and one to four products | The products and the words come and go. The photo stays. |
| That photo, and an image of the finished thing on the last step | The same, and the finished image arrives with that step |
| A transparent image for each step | The thing is made, piece by piece |

Start with the first row. You can add step images at any time.

## The parts of the section

The section itself has three settings:

| Setting | What it does |
| --- | --- |
| **Color scheme** | The color around the scene, its heading and its text |
| **Blog post** | A blog post that has a shopping list. The list is shown at the end of the scene. |
| **Shopping list color scheme** | The background of that list |

Everything else is in three fixed blocks: **Image and steps**, **Opening text** and **Shopping list**.

### Image and steps

| Setting | What to enter |
| --- | --- |
| **Image** | The thing you make, before anything is added. Take the photo from straight above, with the object in the middle, filling about five sixths of the height. 3200 x 1800px .jpg |
| **Mobile image** | A tall photo of the same object, nearly as wide as the photo. 1600 x 2850px .jpg. Without it, the first image is used. |
| **Shape of the object** | **Round** (default), **Square** or **Whole picture**. See below. |
| **Heading, above the object** | Stands at the top, at the start of the line |
| **Heading, below the object** | Stands at the foot, at the end of the line |

**Shape of the object** tells the theme what the heading passes behind, and where step images go.

- **Round**: a plate, a bowl, a pot. The letters pass behind its edge.
- **Square**: a tile, a board, a tray. The heading stands beside it, so nothing is covered.
- **Whole picture**: a photo without one clear object. The heading stands on top, and step images cover the whole photo.

The two parts of the heading are sized to the room they have. Short words come out largest: one or two words to each part.

### Step

Add one to four **Step** blocks inside **Image and steps**. A fifth is not shown.

| Setting | What to enter |
| --- | --- |
| **Product** | The product that does this step. Its image comes in from the side. |
| **Product image** | Optional. Used instead of the product's own image, such as a jar with its lid off. A .png with a transparent background. |
| **Image added in this step** | Optional. An image of what the product leaves behind. |
| **How the image arrives** | See [below](#how-the-image-arrives). |
| **Heading** | One to three words |
| **Text** | 15 words at most. On a phone it stands over the object in two lines, and a longer text makes the heading smaller. |

Give every step a **Product** or a **Product image**. A step with neither shows a placeholder.

### Opening text

The sentence beside the object before anything moves. Add **Text** and **Button** blocks inside it. **Style** Link suits most images; Primary and Secondary show a real button. **Show a link to the list** adds a link, "Skip to the list", for customers who want to buy right away.

### Shopping list

The list at the end. It comes from the **Blog post** you chose on the section. Without one, or when that post has no list, it is made of the **Shopping list item** blocks you add here. See [The shopping list](../list/).

### Other blocks

Heading, text, image, button and app blocks that you add to the section itself are shown after the scene, on an ordinary part of the page.

## Step images {#step-images}

A step image shows only what that step adds, on a transparent background: the oil, the basil, the cream, the soil.

**Size and place.** For Round and Square, it is a square that covers the object exactly. If your scene image is 3200 x 1800px, that square is the 1500 x 1500px in the middle of it. In a phone image of 1600 x 2850px, the object should be about 1510px wide, because the same step images are used there.

1. Photograph the scene with a camera on a stand, from straight above. Don't move the camera again.
2. Add the first thing. Take a second photo. Add the next. Take a third.
3. In an image editor, open each photo and crop it to the same square in the middle.
4. Remove everything except what was added in that photo.
5. Save as .png at 1600 x 1600px.

For **Whole picture**, a step image covers the whole photo, so make it the same shape as the **Image** (for example 1600 x 900px). Every way of arriving works with it. On a phone with a **Mobile image**, the sides of a wide step image are cut off. Leave **Mobile image** empty if that hurts.

If you can't make transparent images, crop the photo of the finished thing to the same square and use it on the last step with **Fade** or **Spread (wiped on)**. Because it covers the object exactly, it reads as before and after.

## How the image arrives

| Choice | What happens | Good for |
| --- | --- | --- |
| **Fade** (default) | The image fades in | Anything; whole photos; a plant |
| **Scatter (loose pieces)** | Each separate piece in the image falls by itself | Salt flakes, herbs, pebbles, beads |
| **Pour (liquids)** | A stream runs from the product, and the image spreads from where it lands | A bottle, can or jar that pours from its top |
| **Pour, from a spout on the right** | The same, from a spout on the right of the product's image | A watering can or jug with its spout on the right |
| **Pour, from a spout on the left** | The same, from a spout on the left. The product works from the other side. | The same can, photographed the other way around |
| **Spread (wiped on)** | The image is wiped on from the top | Cream, jam, soil, paint |

### Loose pieces

For **Scatter (loose pieces)**, the theme looks for the separate pieces in your image. There is nothing to cut up and nothing to place.

- The pieces must not touch. Two that touch fall as one.
- Use up to 140 pieces.
- Leave soft shadows out of the image. The theme draws a shadow under each piece, and painted shadows can join pieces together.
- One piece must not fill most of the image.

If the theme finds too many pieces, or one very large one, the image fades in instead.

### Pouring

- The stream takes its color from the step image. A dark, mostly see-through image, such as wet soil, gives a stream of water.
- The stream needs **Image added in this step**. Without it, the product tips and nothing pours.
- The stream needs a cut-out of the product. With a photo of the product, the step image still spreads but there is no stream.
- The theme finds the opening by itself: the highest part of the product for **Pour (liquids)**, or the tip of the spout on the side you chose. Use a **Product image** with the lid off so the stream starts at the opening.

## What each screen shows

**Computers and tablets held sideways.** The object is in the middle. Products come in on the left and stay there when they are done. The words stand on the right, and the list ends up there. In a low window the note under the list's button is left out. On squarer screens the object moves aside to make room.

**Phones and tablets held upright.** The words stand over the object and the products work under it. The list comes up from the bottom of the screen. The note under the button is left out here.

**Right-to-left languages.** The scene itself keeps its direction. The words and the list turn around.

### Without the animation {#without-the-animation}

Some customers see an ordinary page instead of the moving scene:

- customers who asked their device to reduce motion
- a phone held sideways, and very wide, low windows
- a browser where scripts are off or did not load

They see the finished scene with all step images in place, then the steps with their products and words, then the list. The list can be bought here too. Only the sentence of the opening text is left out on a phone held sideways. Its links stay. Check this page too: the words have to make sense without the movement.

## Worked examples

The product names are made up. Use your own.

### Food: a tomato salad

- **Image**: a plate of sliced tomatoes on a cloth. **Shape of the object**: Round.
- **Heading, above the object** "Dinner" and **Heading, below the object** "Done"

| Step | Product | Image added in this step | How the image arrives | Text |
| --- | --- | --- | --- | --- |
| Salt | Flaky salt | Salt flakes that don't touch | Scatter (loose pieces) | A good pinch, from high up, so it lands evenly. |
| Oil | Olive oil, with a **Product image** of the open bottle | The shine and pools of oil | Pour (liquids) | More than you think. The bread will deal with it. |
| Finish | Vinegar | Torn basil leaves | Scatter (loose pieces) | A few drops, then the basil, and to the table. |

### Skincare: a morning routine

- **Image**: one wet bathroom tile. **Shape of the object**: Square.

| Step | Product | Image added in this step | How the image arrives | Text |
| --- | --- | --- | --- | --- |
| Wash | Gel cleanser | Foam | Spread (wiped on) | One pump on wet skin. |
| Serum | Serum | Drops, flattened | Spread (wiped on) | Three drops while your skin is damp. |
| Cream | Face cream | A swipe of cream | Spread (wiped on) | A little goes on last. |

### Yarn: a hat

- **Image**: a ball of yarn on a colored surface. **Shape of the object**: Round.

| Step | Product | Image added in this step | How the image arrives | Text |
| --- | --- | --- | --- | --- |
| Cast on | Circular needle | The brim of the hat, over the yarn | Spread (wiped on) | 80 stitches, joined in a circle. |
| Close up | Stitch markers | The finished hat | Fade | Decrease until eight stitches are left. |
| Top it | Pom-pom maker | The pom-pom | Scatter (loose pieces) | Use up the rest of the ball. |

### Plants: potting up

- **Image**: an empty clay pot from above. **Shape of the object**: Round.

| Step | Product | Image added in this step | How the image arrives | Text |
| --- | --- | --- | --- | --- |
| Gravel | Gravel | Separate stones | Scatter (loose pieces) | A few over the hole. |
| Soil | Potting mix | Soil up to the rim | Spread (wiped on) | Leave an inch at the top for water. |
| Plant | Fern | The plant from above | Fade | Set it in and press lightly. |
| Water | Watering can, spout on the right | Wet, dark soil | Pour, from a spout on the right | Slowly, until it runs out of the hole. |

### With one photo

Any of these works with only the first image. Leave **Image added in this step** empty in every step. The products still come in, the words still change, and the list still appears at the end.

## The header over the scene

When the Scrolling scene is the first section of a page, the header has no background of its own while the scene is in view. It becomes solid when the scene moves on.

## End on the same image

The [Image banner](../sections/signature#image-banner) section shows the same kind of image and heading, without steps. Open the home page on an empty plate and close on an eaten one, or the other way around.

## If something looks wrong

| What you see | What to do |
| --- | --- |
| The step image is off to one side | Crop it to the square in the middle of the scene image. Both have to come from the same camera position. |
| The pieces fade in instead of falling | They touch, there are more than 140, or one fills most of the image |
| Several pieces fall as one lump | Remove the shadows that join them |
| Nothing pours | Use a cut-out of the product, and fill in **Image added in this step** |
| The stream starts in the wrong place | Choose the pour for the side the spout is on, and use an image with the lid off |
| A white box slides in | The product image is a .png or .webp with a white background. See [Images](../pictures/). |
| A step's heading is small on a phone | Shorten the step's **Text** or **Heading** |
| Nothing moves at all | Check whether your device is set to reduce motion |
