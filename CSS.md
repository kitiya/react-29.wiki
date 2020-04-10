# Intro to CSS
## The box model properties
The CSS box model is essentially a box that wraps around every HTML element. It consists of: margins, borders, padding, and the actual content. 


#### The Box Model Fix
``` css
html {
  box-sizing: border-box;
}

*, *:before, *:after {
  box-sizing: inherit;
}
```


## The `display` Property
The `display` property specifies if/how an element is displayed. It is the most important CSS property for controlling layout.

#### Syntax
```css
display: value;
```
#### Property Values
* `block`, `inline`, `inline-block`, `contents`, `flex`, `grid`, `none`, etc...

#### Difference between `display:none` and `visiblity: hidden`

* `visibility:hidden` hides the element, but it still takes up space in the layout.
* `display:none` removes the element from the document. It does not take up any space.
* [Example from w3schools.com](https://www.w3schools.com/css/tryit.asp?filename=trycss_display)


## The `position` Property
The `position` property specifies the type of positioning method used for an element.

There are five different position values:
* `static` - this is the default value, all elements are in order as they appear in the document.
* `relative` - the element is positioned relative to its normal position.
* `fixed` - the element is positioned related to the browser window. It always stays in the same place even if the page is scrolled.
* `absolute` - the element is positioned absolutely to its first positioned parent.
* `sticky` - the element is positioned based on the user's scroll position. It basically acts like `position: relative` until an element is scrolled beyond a specific offset, in which case it turns into `position: fixed`, causing the element to "stick" to its position instead of being scrolled out of view. 

Elements are then positioned using the following properties:
* `top`, `bottom`, `left`, `right`

However, these properties will not work unless the `position` property is set first. The `position` property can be used (depending on the position value) to arrange elements relative to its current position, its containing element, or the browser viewport.



# Styles & Colors
## Color Palette Generator
* [coolors](https://coolors.co/browser/latest/1)

## Other Resources
* [UI Gradients](https://uigradients.com/)
* [illustrated.dev UI](https://illustrated.dev/)
* [Polygon](https://bennettfeely.com/clippy/)
* [CSS Patterns](https://leaverou.github.io/css3patterns/)


# Images
* [Lorem Picsum](https://picsum.photos/)
* [unDraw: Open-source illustrations](https://undraw.co/)
* [Robohash: GENERATE UNIQUE IMAGES FROM ANY TEXT](https://robohash.org/)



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

What selectors win out in the cascade depends on:
* Specificity
* Importance
* Source Order

#### Other Resources
* [CSS Specificity Calculator](https://specificity.keegan.st/)
* [CSS Selector Exercise](https://flukeout.github.io/)



# CSS Layouts
## Flexbox
* [Flexbox guide](https://flaviocopes.com/flexbox/#vertical-and-horizontal-alignment)
* [Flexbox Cheatsheet](https://darekkay.com/dev/flexbox-cheatsheet.html)
* [FlexboxFroggy Exercise](http://flexboxfroggy.com/)


## Grid Layout

```css
.container {
display: grid;
grid-template-columns: repeat(4, 1fr); /* general usage */
grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); /* more responsive approach */
grid-template-rows: 1fr;
grid-gap: 10px;
}
```
* [Grid: a simple visual cheatsheet](http://grid.malven.co/)
* [Grid Layout](https://www.lynda.com/CSS-tutorials/Welcome/622088/651299-4.html)
* [CssGridGarden Exercise](http://cssgridgarden.com/)




# CSS Responsive
* [Freecodecamp: Responsive Web Design Exercises](https://www.freecodecamp.org/learn/responsive-web-design/basic-css/)
* [Masonry: Cascading grid layout library](https://masonry.desandro.com/)


## Media Queries
* [Media Query](https://glennmccomb.com/articles/useful-sass-scss-media-query-mixins-for-bootstrap/)



# CSS Transitions and Transformations
* [Thoughtbot: Transition and transforms](https://thoughtbot.com/blog/transitions-and-transforms)



# CSS Animations
* [Thoughtbot: Animation for beginners](https://thoughtbot.com/blog/css-animation-for-beginners)
* [Animate.css](https://daneden.github.io/animate.css/)
* [React Particles](https://www.npmjs.com/package/react-particles-js)
* [Animation Tools](https://www.producthunt.com/alternatives/particles-js)
* [20 Useful react animation libraries](https://bashooka.com/coding/20-useful-react-animation-libraries/)


# Themes and Templates
* [Visme: Color Schemes](https://visme.co/blog/website-color-schemes/)
* [Mashup Templates](http://www.mashup-template.com/)
* [Cruip: Landing page templates for startups](https://cruip.com/)
* [Creative Tim](https://www.creative-tim.com/)
* [mdbootstrap](https://mdbootstrap.com/freebies/)



# CSS 3rd Party Libraries
* [Bootstrap SCSS Repo](https://github.com/twbs/bootstrap/tree/v4-dev/scss)
* [Tachyons: lightweight CSS library](http://tachyons.io/)



# Sass
* [SCSS Tutorial](https://www.youtube.com/watch?v=_a5j7KoflTs)
* [7 Sass techniques to help you write better code](https://www.devbridge.com/articles/7-sass-techniques-to-help-you-write-better-code/)
* [Structuring your Sass Projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
* [css-tricks: Sass Techniques from the Trenches](https://css-tricks.com/sass-techniques-from-the-trenches/)



# Other Resources
* [10 Best Website Templates for Your Online Portfolio 2020](https://www.youtube.com/watch?v=C_TYCdq9VZo)



# Exercises
* [Codepip: Learn to code by playing games](https://codepip.com/)