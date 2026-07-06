# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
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

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Links

- Solution URL: [https://www.frontendmentor.io/solutions/product-preview-card-component-built-with-flexbox-and-picture-tag-Z103](https://www.frontendmentor.io/solutions/product-preview-card-component-built-with-flexbox-and-picture-tag-Z103)
- Live Site URL: [https://kiandavey.github.io/product-preview-card-component/](https://kiandavey.github.io/product-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (Variables)
- Flexbox layouts
- Mobile-first workflow
- HTML5 `<picture>` element for art direction responsive images

### What I learned

This project provided excellent practice for working with responsive assets and handling tricky CSS specificity clashes. I learned how to use the HTML5 `<picture>` element properly to swap between art-directed mobile and desktop image variations without relying on messy CSS background swaps.

I am particularly proud of using a robust mobile-first structure for the multi-state asset assembly:

```html
<picture>
  <source media="(min-width: 768px)" srcset="./images/image-product-desktop.jpg">
  <img src="./images/image-product-mobile.jpg" alt="Gabrielle Essence Chanel Paris Perfume bottle lying flat on a surface surrounded by green leaves">
</picture>
```
```css
/* Specific container targeting prevents styling rules from inadvertently stretching the small cart icon asset */
.product-card picture img {
    width: 100%;
    height: 100%;
    object-fit: cover; 
}
```

## Continued development
Moving forward, I want to dive deeper into CSS specificity and master layout engines like CSS Grid for multi-dimensional cards. I also aim to keep focusing on accessibility optimizations, such as using hidden screen reader descriptions and blank alt strings on presentation-only decorative icons inside standard action elements.

## AI Collaboration
Tools Used: Gemini

Usage Strategy: Assisted in diagnosing a CSS specificity override that forced the shopping cart icon SVG to stretch out of proportion on desktop widths, refactoring the responsive layout properties from an accidental vertical block flow into a clean side-by-side flexbox wrapper, and streamlining Google Fonts selection calls into a single combined file request string.

## Author
Frontend Mentor - @kiandavey