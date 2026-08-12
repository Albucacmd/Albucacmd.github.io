# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents
  - [Screenshot](#screenshot)
  - [Links](#links)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

### Screenshot

![](./projectscreenshot.jpeg)

### Links

- Live Site URL: [Add live site URL here](https://albucacmd.github.io/)

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow

### What I learned
I learned to use Flexbox as a replacement for margins and padding, ensuring that container layouts remain stable and consistent across all screen sizes.

```css
 body {
  background-color: hsl(212, 45%, 89%);
  margin: 0; 
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;}
```

I've learned also how to adapt an image's size to a certain container.
```css
img {
  width: 100%;
  border-radius: 10px;
  width: calc(100% + 60px);  
  margin-left: -30px;
  margin-top: -15px;}
  ```

### Continued development

I still need to improve my knowledge with flexboxes an Mobile adaptations.

### AI Collaboration
I've used Gemini PRO to help me understand the usage of Flexbox

## Author
- Frontend Mentor - [@Albucacmd](https://www.frontendmentor.io/profile/Albucacmd)
