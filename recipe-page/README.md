# Frontend Mentor - Recipe page solution

This is my solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). It's a newbie-level challenge: build one recipe page from a mobile design (375px) and a desktop design (1440px) using HTML and CSS only.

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
  - [AI collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Build a recipe page that matches the two JPG designs as closely as possible, using the provided fonts, colors, and photo. The page has a photo, a title and intro, a preparation time box, an ingredients list, numbered instructions, and a nutrition table. It has to work from 320px wide up to large screens.

### Screenshot

![Recipe page at desktop width](./screenshot-desktop.png)

### Links

<!-- TODO: confirm both URLs after the folder is pushed and the live site rebuilds -->

- Solution URL: [GitHub repository](https://github.com/gitguerz/frontendmentor-lessons-and-challenges/tree/main/recipe-page)
- Live site URL: [frontendmentor.guerz.lol/recipe-page](https://frontendmentor.guerz.lol/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup (`main`, `article`, `section`, `ul`, `ol`, and a real `table`)
- Plain CSS, with no framework or preprocessor
- Mobile-first layout with one `min-width` media query at 48rem
- Local fonts loaded with `@font-face`: Young Serif and the Outfit variable font

### What I learned

The biggest lesson was where padding should live. On phones the photo touches both screen edges while the text has 32px of space around it. On desktop everything sits inside a card with 40px of padding. I wrapped the text in a `recipe__content` div, gave it padding on mobile, and set that padding to 0 on desktop so the card's own padding isn't doubled.

```css
.recipe__content {
  padding: 2rem;
}

@media (min-width: 48rem) {
  .recipe__content {
    padding: 0;
  }
}
```

A few smaller things also stuck:

- Images display at their natural size, so mine spilled out of the card until I set `width: 100%` and `height: auto`. Adding `display: block` removed the small gap browsers leave under inline images.
- Young Serif only comes in one weight. Headings are bold by default, so the browser faked a bold version until I set `font-weight: 400`.
- `::marker` colors the bullets and numbers without touching the text.

```css
.ingredients li::marker,
.instructions li::marker {
  color: hsl(14, 45%, 36%);
}
```

- When two rules have the same specificity, the later one wins. That's why `padding-left: 0.5rem` on the table's value cells beats the shared `2rem` padding written above it.
- Vertical margins that touch collapse into the larger one, so the gap under the intro paragraph is 32px, not 48px.
- `line-height: 1.5` on `body` is inherited by every element. The title needed its own `line-height: 1` so a two-line title stays tight on phones.

### Continued development

- Write the CSS mobile-first from the start. I wrote the card desktop-first, then undid it with a `max-width` query before rewriting it.
- Put the colors in CSS custom properties. The same `hsl()` values appear in several rules, and a typo in one is easy to miss.

### Useful resources

<!-- TODO: delete any link below that you didn't use -->

- [MDN: @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) - how the font name, file path, and weight range fit together.
- [MDN: ::marker](https://developer.mozilla.org/en-US/docs/Web/CSS/::marker) - which properties work on list bullets and numbers.
- [MDN: Mastering margin collapsing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_box_model/Mastering_margin_collapsing) - why the gaps between my elements didn't add up the way I expected.

### AI collaboration

I used Claude as a tutor on this build. It wrote the semantic HTML scaffold, with a comment on every line, and I made the CSS decisions. For the CSS it gave hints instead of code, asked me to compare my page with the design images, and pointed out differences I had missed, like the image overflowing the card and the doubled gap under the photo on mobile.

What worked: I had to explain my reasoning before changing anything, so every rule has a reason behind it. What didn't: it was slow, and I lost a few rounds looking at a stale page instead of the saved CSS.

## Author

- Website - [guerz.lol](https://guerz.lol)
- LinkedIn - [Nicholas Guerzon](https://www.linkedin.com/in/nicholas-guerzon/)
- Frontend Mentor - [gitguerz](https://www.frontendmentor.io/profile/gitguerz)

## Acknowledgments

Challenge, design files, fonts, and photo by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).
