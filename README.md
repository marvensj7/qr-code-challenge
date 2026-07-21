# Frontend Mentor - QR Code Component Solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [What I Learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The Challenge

The goal was to build out a QR code component and get it looking as close as possible to the provided design across screen sizes, using the colors, fonts, and spacing from the style guide.

## My Process

### Built With

- Semantic HTML5 markup
- CSS Flexbox (for centering the card in the viewport)
- Google Fonts (Outfit)
- Mobile-first, responsive layout

### What I Learned

This challenge reinforced how to center an element both horizontally and vertically using Flexbox on the `body`:

```css
body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}
```

I also practiced pulling exact values straight from a style guide (colors as HSL, the 15px paragraph size, the Outfit font weights 400 and 700) instead of guessing, and using `text-align: center` on the card so it cascades down to the heading and paragraph rather than styling each one separately.

### AI Collaboration

I used Claude as a mentor to work through this challenge checkpoint by checkpoint: HTML structure first, then CSS, then the Git and submission workflow. Rather than just receiving finished code, I had each part explained in cause-and-effect terms so I understood *why* it worked before moving on. This worked well for building the component while actually retaining the underlying concepts.

## Author

- GitHub - [@marvensj7](https://github.com/marvensj7)
- Frontend Mentor - [@marvensj7](https://www.frontendmentor.io/profile/marvensj7)