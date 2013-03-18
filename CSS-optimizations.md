**Work In Progress**

## List of optimizations done by clean-css

### Basic Optimizations
* Removing trailing semicolon(s)
  ```css
  .class{top:1px;color:green;;}
  ```
  becomes
  
  ```css
  .class{top:1px;color:green}
  ```

* Removing whitespace around selectors, attributes & values
  ```css
  body {
      padding-top: 0   
  }
  ```
  
  becomes
  
  ```css
  body{padding-top:0}
  ```

* Removing line breaks
  ```css
  body {
      padding-top:0
      
  }
  
  h1,
  h2 {
      font-weight:500
  }
  ```
  
  becomes
  
  ```css
  body{padding-top:0}h1,h2{font-weight:500}
  ```

* Removing quotes if not needed
  ```css
  a { 
    font:12px 'Helvetica',"Arial";
    background:url("/some/nice/picture.png");
  }
  ```
  
  becomes
  
  ```css
  a{font:12px Helvetica,Arial;background:url(/some/nice/picture.png)}
  ```

* Removing comments when using --s0 switch, default is off
* Removing invalid `@charset` declarations
* Minification of `font-weight`
* Minification of `0`
* Minification of color properties
* Minification of multi-line strings

  ```css
  .test[title="my very long \
  title"] {
      background-image: url("my/very/long/\
  path")
  }
  ```

  becomes
  
  ```css
  .test[title="my very long title"]{background-image:url(my/very/long/path)}
  ```
