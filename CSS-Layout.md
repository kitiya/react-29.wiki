# CSS Selectors
Cascading Style Sheets at the most basic level it indicates that the order of CSS rules matter. 

* `.class`
* `#id`
* `*`
* `element`
* `element, element`
* `element element`
* `element > element`
* `element + element`
* `:hover`
* `:last-child`
* `:first-child`
* `!important` (not recommended)


What seletors win out in the cascade depends on:
* Specificity
* Importance
* Source Order

#### Resources
* [CSS Specificity Calculator](https://specificity.keegan.st/)
* [CSS Selector Exercise](https://flukeout.github.io/)

# The box model properties
The CSS box model is essentially a box that wraps around every HTML element. It consists of: margins, borders, padding, and the actual content. The image below illustrates the box model:

![box_model](https://upload.wikimedia.org/wikipedia/commons/7/7a/Boxmodell-detail.png)
### The Box Model Fix
``` css
html {
  box-sizing: border-box;
}

*, *:before, *:after {
  box-sizing: inherit;
}
```

# The `display` Property
The `display` property specifies if/how an element is displayed. It is the most important CSS property for controlling layout.

### Syntax
```css
display: value;
```
#### Property Values
* block
* inline
* inline-block
* contents
* flex
* grid
* none
* etc...

### Difference between `display:none` and `visiblity: hidden`

* `visibility:hidden` hides the element, but it still takes up space in the layout.
* `display:none` removes the element from the document. It does not take up any space.
* [Example from w3schools.com](https://www.w3schools.com/css/tryit.asp?filename=trycss_display)

# The `position` Property
The `position` property specifies the type of positioning method used for an element.

There are five different position values:
* `static`
* `relative`
* `fixed`
* `absolute`
* `sticky`

Elements are then positioned using the following properties:
* `top`
* `bottom`
* `left`
* `right`

However, these properties will not work unless the `position` property is set first. The `position` property can be used (depending on the position value) to arrange elements relative to its current position, its containing element, or the browser viewport.

# Flexbox
* [Flexbox Cheatsheet](https://darekkay.com/dev/flexbox-cheatsheet.html)
* [FlexboxFroggy Exercise](http://flexboxfroggy.com/)


# Grid Layout

# Responsive CSS
* [Freecodecamp: Responsive Web Design Exercises](https://www.freecodecamp.org/learn/responsive-web-design/basic-css/)

# Animation
* [Animate.css](https://daneden.github.io/animate.css/)

# Template
* [Mashup Templates](http://www.mashup-template.com/)

# Exercises
* [Codepip: Learn to code by playing games](https://codepip.com/)
