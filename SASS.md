# SASS TUTORIALS
* [SCSS Tutorial](https://www.youtube.com/watch?v=_a5j7KoflTs)
* [7 Sass techniques to help you write better code](https://www.devbridge.com/articles/7-sass-techniques-to-help-you-write-better-code/)
* [Structuring your Sass Projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
* [css-tricks: Sass Techniques from the Trenches](https://css-tricks.com/sass-techniques-from-the-trenches/)

# MIXINS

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

#### Mixin Resources
* [Responsive Desing: Helpful SASS mixins](https://responsivedesign.is/articles/helpful-sass-mixins/)
* [Simple SASS mixins to handle responsive breakpoints](https://medium.com/developing-with-sass/creating-a-dead-simple-sass-mixin-to-handle-responsive-breakpoints-889927b37740)

## Responsive Font Size
* [Using a Mixin to Take the Math out of Responsive Font Sizes](https://css-tricks.com/using-a-mixin-to-take-the-math-out-of-responsive-font-sizes/#article-header-id-2)

```
npm install rfs
```

**styles.scss**
```scss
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