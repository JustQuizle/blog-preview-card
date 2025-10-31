# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Links

- Solution URL: [Add solution URL here](https://github.com/JustQuizle/blog-preview-card.git)
- Live Site URL: [Add live site URL here](https://justquizle.github.io/blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CUBE css
- [Utopia.fyi] https://utopia.fyi/

### What I learned

Firstly, I had to do some research on how to responsively changed the font size as I noticed they change between mobile view and desktop. This led me to a website called utopia.fyi, which allowed me to use clamp to change the font size gradually instead of abruptly.

Along with this I tried to better my understanding of CSS and how to layout my styles, which led me to find CUBE css, which is a methodology. It takes inspiration from BEM, however I found myself liking this. As I focus on composition first I found a very useful snippet from Piccalilli which controls the spacing.

```css
.flow > * + * {
  margin-block-start: var(--flow-space, 1em);
}
```

### Continued development

I definitely want to put more emphasis on my learning of responsive design, and how to achieve it in the most efficient way using CSS. Especially since my background has been on web application which does not require any responsiveness really

## Author

- Frontend Mentor - [@JustQuizle](https://www.frontendmentor.io/profile/JustQuizle)
