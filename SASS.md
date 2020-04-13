# SASS TUTORIALS
* [SCSS Tutorial](https://www.youtube.com/watch?v=_a5j7KoflTs)
* [7 Sass techniques to help you write better code](https://www.devbridge.com/articles/7-sass-techniques-to-help-you-write-better-code/)
* [Structuring your Sass Projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
* [css-tricks: Sass Techniques from the Trenches](https://css-tricks.com/sass-techniques-from-the-trenches/)

# MIXINS
* GitHub: [Bootstrap Mixins](https://github.com/twbs/bootstrap/tree/master/scss/mixins)
#### Building Off of Bootstrap
```scss
@mixin breakpoint($class) {
  @if $class == xs {
    @media (max-width: 767px) { @content; }
  }
 
  @else if $class == sm {
    @media (min-width: 768px) { @content; }
  }
 
  @else if $class == md {
    @media (min-width: 992px) { @content; }
  }
 
  @else if $class == lg {
    @media (min-width: 1200px) { @content; }
  }
  
  @else if $class == xl {
    @media (min-width: 1800px) { @content; }
  }

  @else {
    @warn "Breakpoint mixin supports: xs, sm, md, lg, xl";
  }
}
```
#### Using the Mixin Within Your Code
```scss
aside.primary {
  float: right;
  width: 350px;
  @include breakpoint(sm) {
    float: none;
    width: 100%;
  }
}
```

#### Breakpoints

 
| Size | Bootstrap | Material UI | Kitiya |
|:--:|:--:|:--:|:--:|
| xs | 767 | 0 | 599 |
| sm | 768 | 600 | 600 |
| md | 992 | 960 | 900 |
| lg | 1200 | 1280 | 1200 |
| xl | 1800 | 1920 | 1800 |


#### Mixin Resources
* [Responsive Desing: Helpful SASS mixins](https://responsivedesign.is/articles/helpful-sass-mixins/)
* [Simple SASS mixins to handle responsive breakpoints](https://medium.com/developing-with-sass/creating-a-dead-simple-sass-mixin-to-handle-responsive-breakpoints-889927b37740)

## Responsive Font Size
* [Using a Mixin to Take the Math out of Responsive Font Sizes](https://css-tricks.com/using-a-mixin-to-take-the-math-out-of-responsive-font-sizes/#article-header-id-2)

First and foremost, RFS needs to be installed on the project. It’s available in npm and Yarn:
```
npm install rfs
```

**styles.scss**
```scss
/* import the rfs mixin */
@import "~rfs/scss";

body {
  @include font-size(20px);
  @include font-size(1.125rem);
}

h1 {
  @include font-size(50px);
  @include font-size(4.5rem);
}
h2 {
  @include font-size(40px);
  @include font-size(3.75rem);
}
h3 {
  @include font-size(30px);
  @include font-size(1.5rem);
}
```
Both `px` and `rem` units are also supported. If a value without a unit is passed, `px` is used by default. The font sizes are always rendered in `rem` (in combination with `vw`) to make sure the font sizes also increase when the default font size is increased in the browser (this is a feature often used by visually impaired people).