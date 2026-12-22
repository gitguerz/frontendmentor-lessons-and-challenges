# Frontend Mentor - Grid landing page solution

This is my solution to the [Grid landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/grid-landing-page). It's a hero section for a made-up education nonprofit, Bridge Collective: a headline on one side, a 2x2 grid of impact stats on the other, and a menu that opens from the hamburger.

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
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the page depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Open and close the navigation menu at any screen size

### Screenshot

<!-- TODO: add screenshot.jpg to this folder -->

![Desktop view of the Grid landing page](./screenshot.jpg)

### Links

<!-- TODO: confirm both URLs after the folder is pushed and the live site rebuilds -->

- Solution URL: [GitHub repository](https://github.com/gitguerz/frontendmentor-lessons-and-challenges/tree/main/grid-landing-page)
- Live site URL: [frontendmentor.guerz.lol/grid-landing-page](https://frontendmentor.guerz.lol/grid-landing-page/)

## My process

### Built with

- Semantic HTML5 markup (`header`, `main`, two `section`s, a `ul` of stat cards, `footer`, and a `nav` for the menu)
- Plain CSS, with no framework or preprocessor
- CSS custom properties for the style guide colors
- CSS Grid, with `grid-template-areas` inside each card
- Mobile-first layout with `min-width` media queries at 48rem and 64rem
- The HTML `popover` attribute for the menu, so it opens and closes with no JavaScript
- The Inter variable font, loaded locally with `@font-face`

### What I learned

**Planning the HTML on paper first.** Before writing any code, I sorted everything in the design into `header`, `main` and `footer`, then split `main` into a hero section and a stats section. That made the rest of the build a lot calmer.

**Heading order inside each card.** In the HTML, the `h3` comes before the big number, so a screen reader user jumping through headings hears "Students reached" and then "2.4M". The stats section also has an `h2` that's hidden on screen but still read out, so the heading outline stays page title → section → stat.

```html
<h2 class="visually-hidden">Our impact in numbers</h2>
```

**Drawing a card as a map.** `grid-template-areas` let me write out the card layout in words. The `1fr` row soaks up the leftover space, which pushes the title and description to the bottom.

```css
.stat-card {
  display: grid;
  grid-template-areas:
    "icon number"
    ". ."
    "title title"
    "description description";
  grid-template-rows: auto 1fr auto auto;
  min-height: 20.5rem;
}
```

**Hairlines without borders.** The lines between the cards aren't borders. The list gets a lighter blue background and a 1px gap, and each card is painted the darker blue, so only the gaps show through. When the grid becomes 2x2 on bigger screens, the lines between the columns show up the same way.

```css
.stat-list {
  display: grid;
  gap: 1px;
  background-color: var(--blue-400);
}
```

**A menu with no JavaScript.** The `popover` attribute opens and closes the menu from plain HTML. The hamburger points at the menu's `id`, the X uses `popovertargetaction="hide"`, and the browser handles Esc and clicking outside for free. `::backdrop` draws the dark overlay.

```html
<button class="menu-button" popovertarget="menu" aria-label="Open menu">
```

**Comments that explain the why.** I tried to comment the choices I'd forget later, like why a heading is hidden or why the list is a list, instead of labeling what every line does.

### Continued development

- The tablet layout and the card hover color are my best estimates from the JPG designs. I'd like to check them against the Figma file.
- Once I'm working with JavaScript, I want to try the extras from the challenge: sliding the menu in, trapping focus inside it while it's open, and counting the stat numbers up from zero.
- Keep practicing mobile-first media queries until picking breakpoints feels natural.

### Useful resources

- [MDN: Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API) - How `popover`, `popovertarget` and `::backdrop` work together.
- [MDN: grid-template-areas](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-areas) - The reference for naming grid zones.
- [CSS-Tricks: A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) - The visual guide I keep coming back to.

## Author

- Website - [guerz.lol](https://guerz.lol)
- LinkedIn - [Nicholas Guerzon](https://www.linkedin.com/in/nicholas-guerzon/)
- Frontend Mentor - [gitguerz](https://www.frontendmentor.io/profile/gitguerz)

## Acknowledgments

Challenge, design files and font by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).
