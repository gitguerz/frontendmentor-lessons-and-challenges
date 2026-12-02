# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Desktop view of the social links profile card on a dark background](./screenshot-desktop.png)
![Mobile view of the social links profile card on a dark background](./screenshot-mobile.png)

### Links

- Solution URL: [https://github.com/gitguerz/frontendmentor-lessons-and-challenges/tree/main/social-links-profile](https://github.com/gitguerz/frontendmentor-lessons-and-challenges/tree/main/social-links-profile)
- Live Site URL: [frontendmentor.guerz.lol/social-links-profile](https://frontendmentor.guerz.lol/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup (`main`, `h1`, `ul`, `footer`)
- Flexbox for centering the card
- CSS Grid for the list of links
- One media query for the mobile layout
- Self-hosted Inter variable font with `@font-face`
- HSL colors

### What I learned

**Center on `main`, not `body`.** I first made `body` a flex row. That put the footer in the same row as the card, and at 320px wide the card shrank to 199px. Moving `display: flex` and `min-height: 100vh` onto `main` fixed it and left the footer below the card.

**DevTools height is content height.** A link's Computed height read 21px. The 12px of padding on top and bottom adds to that, so each button is 45px tall, the same as the mockup.

**Margins, gap and line-height.** The default `ul` margins (16px top and bottom) pushed the card taller than the design. I switched the list to a grid with `gap: 1rem` and set `margin: 1.5rem 0 0`. A grid gap adds no space before the first item or after the last one. A unitless `line-height: 1.5` on the card scales with each element's font size, so the 24px name gets 36px and the 14px text gets 21px. That brought the desktop card to the mockup's 611px.

**One media query for mobile.** The card has a 24rem max-width and 3rem of space on each side, so below 27rem (432px) the card is narrower than its max. I shrank the padding there so the card matches the 375px mockup (327px wide, 579px tall, buttons 279px wide).

```css
@media (max-width: 27rem) { /* screens below 27rem (432px) */
  .profile-card { padding: 1.5rem; } /* 24px on all four sides, to match the mobile mockup */
}
```

**Contrast and focus.** The footer link needed a lighter blue. `hsl(228deg 36.57% 61.84%)` reads 5.36:1 in the DevTools color picker, above the 4.5:1 AA minimum for small text. Using `currentColor` lets the focus outline follow the link color.

```css
.attribution a:focus-visible { /* keyboard focus only */
  outline: 2px solid currentColor; /* outline takes the link's own color */
  outline-offset: 3px; /* gap between the link and the outline */
}
```

### Continued development

- Write the small-screen styles as the base rules and add a `min-width` query for desktop. This build went the other way.
- Check every layout at 320px early. The flex bug only showed up there.

### AI Collaboration

I used Claude as a mentor. It asked questions and gave hints instead of writing the CSS, and I wrote every rule myself. We compared my build against the design files by measuring the card, buttons and gaps in pixels, and I checked each number in Brave DevTools. One predicted card height (591px) was wrong. I measured 596px, so I traced the extra space to the `ul` margins instead of trusting the prediction.

GitHub Copilot's auto-suggest added a stray second `h1` ("Social Links Profile") to my HTML. I caught it and deleted it.

## Author

- Website - [Guerz](https://guerz.lol)
- Frontend Mentor - [@gitguerz](https://www.frontendmentor.io/profile/gitguerz)
- Twitter - [@notguerz](https://www.twitter.com/notguerz)