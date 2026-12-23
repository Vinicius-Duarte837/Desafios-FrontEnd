# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Screenshot](./images/Screenshot.png)

### Links

- Solution URL: [GitHub Pages](https://vinicius-duarte837.github.io/Desafios-FrontEnd/06-product-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned

I had some trouble trying to properly fit the picture at its designed space. First I couldn't figure it out why the image was overflowing the div. After some research, I learned about "object-fit" and "object-position" and, after ajusting height and width I was able to place the image at the right place. But I still had a little trouble because somehow the main div component was 6px heigher and left a small strip under the picture, then I had to do more research on how to fix it. The "align-itens: stretch" is something I've seen before, but never used it, but it was helpful on fixing the problem.

```css
.main-image{
    width: 50%;
    align-items: stretch;
    overflow: hidden;
    position: relative;
}

.responsive-picture{
    width: 100%;
    height: 100%;
    display: block;
}

.responsive-picture img{
    display: block;
    width: 100%;
    height: 100%;
    min-height: 100%;
    object-fit: cover;
    object-position: center;
}
```

I could have placed the image as a background, it would have probably been easier, but I already knew about the responsive "picture" tag and wanted to use it for this project.

```html
<picture class="responsive-picture">
    <source media="(max-width: 520px)" srcset="./images/image-product-mobile.jpg" type="image/jpg">
    <img src="./images/image-product-desktop.jpg" alt="product-perfume-desktop">
</picture>
```

### Continued development

I didn't fully understand some of the properties I've seen for this project. I understood the theory on how they work, but I won't fully remember them if I come across a similar problem. It will take some practice before I fully understand their functionalities and be able to apply them without any problem.

### Useful resources

- [W3Schools](https://www.w3schools.com/css/css3_object-fit.asp) - A straightforward and easy to understand guide about how the object-fit worked, it also helped with object-position

## Author

- Frontend Mentor - [@Vinicius-Duarte837](https://www.frontendmentor.io/profile/Vinicius-Duarte837)


