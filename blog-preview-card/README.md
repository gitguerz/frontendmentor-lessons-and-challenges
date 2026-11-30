# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot-desktop.png)
![](./screenshot-mobile.png)

### Links

- Solution URL: [GitHub repo](https://github.com/gitguerz/frontendmentor-lessons-and-challenges)
- Live Site URL: [Live preview](https://frontend.guerz.lol/)

## My process

### Built with

- Semantic HTML5 markup
- Plain CSS in one stylesheet, no frameworks
- Flexbox (the page layout and the author row)
- CSS Grid (centering the card)
- Self-hosted Figtree font loaded with `@font-face`

### What I learned

**`box-sizing: border-box` changes what `max-width` means.** My card was wider than the `max-width` I gave it, because by default padding gets added on top of the width. A universal reset fixed it, and now padding counts inside every element's width:

```css
*,
*::before,
*::after {
  box-sizing: border-box; /* padding and border count inside every element's width */
}
```

**Each font weight needs its own `@font-face` block.** Two weights in one block overwrite each other. Giving each weight its own block with the same `font-family` name lets the browser group them:

```css
@font-face {
  font-family: "Figtree"; /* the name your font-family rule asks for */
  src: url("./assets/fonts/static/Figtree-ExtraBold.ttf") format("truetype"); /* the 800 weight file */
  font-weight: 800; /* tells the browser this file is the 800 weight */
}
```

**Links don't inherit color from their parent.** Browsers give links their own color and underline, so styling the `<h1>` didn't change the link inside it. Font size and weight do inherit, so size and weight live on the title and color and underline live on the link:

```css
.card__title {
  font-size: 1.35rem; /* title size: font-size passes down to the link inside */
  font-weight: 800; /* weight passes down too */
  margin: 0; /* removes the h1's default margin so you control the spacing */
}

.card__link {
  color: hsl(0, 0%, 7%); /* links ignore the h1's color, so the link sets its own */
  text-decoration: none; /* removes the browser's underline */
}
```

**Smaller things that stuck:**

- A hard shadow is a blur of `0`: `box-shadow: 0.7rem 0.7rem 0 <color>`.
- `display: inline-block` makes a `<p>` hug its text, which is how the tag background stops at the word.
- `:focus-visible` gives keyboard users a focus ring without showing one on every mouse click. I used a dark outline, because the yellow from the style guide is too faint on white to see.
- Several values I guessed from the design preview were off (avatar size, name size). Checking by eye in the browser beat guessing.

### Continued development

- Fluid font sizes for small screens without media queries (the challenge suggests `clamp()`). I haven't done this part yet.
- Testing the card at narrow widths, and checking the yellow hover color's contrast on the white card.

### Useful resources

- [MDN: box-sizing](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing) - explained why my card was wider than its `max-width`.
- [MDN: @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) - how to load one file per weight.
- [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - when the focus ring shows and when it doesn't.

### AI Collaboration

I used Claude as a coach while building this. The starter's `AGENTS.md` tells it to give hints and not write the solution, so I wrote the CSS myself and pasted each rule back for feedback.

- **How:** it pointed me toward the cause of bugs (card width, missing `@font-face` blocks, link color), explained why, and checked each pasted rule against the style guide.
- **What worked:** the explanations of causes, like the `box-sizing` one, which I would not have found by guessing.
- **What didn't:** its guesses at sizes from the design image. Its suggested avatar and name sizes were too small, and I settled on my own values by comparing in the browser.

## Author

- Website - [guerz.lol](https://guerz.lol)
- Blog - [blogguerz](https://blogguerz.wordpress.com)
- Frontend Mentor - [@gitguerz](https://www.frontendmentor.io/profile/gitguerz)
