# Laundry Website Hamburger Menu

## Task Objective

The objective of this task was to create a hamburger menu for mobile view using only HTML and CSS.

In the previous responsive task, navbar links were hidden in mobile view. In this task I added a hamburger menu icon which opens the menu from the right side of the screen.

---

## Features Added

- Responsive navbar
- Hamburger menu icon
- Mobile menu using CSS
- Flexbox layout
- Media query for mobile screen
- Hero section responsive design

---

## How Hamburger Menu Works

I used a button for the hamburger icon.

Inside the button I added a div for mobile menu links.

Using CSS :focus pseudo class, the menu becomes visible when the button is clicked.

Example:

```css id="d0g94c"
.menu-btn:focus .mobile-menu{
    display:block;
}