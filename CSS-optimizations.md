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

* Removing empty selectors (with `-e` switch)
  ```css
  body {}
  a { color: #fff; }
  ```

  becomes

  ```css
  a{color:#fff}
  ```

* Removing universal selector
  ```css
  *.class { color: #fff; }
  ```

  becomes

  ```css
  .class{color:#fff}
  ```

* Removing quotes in `font` and `url` (if possible)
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

* Removing quotes in `keyframe` and `animation` (if possible)
  ```css
  @keyframes "stretch" {
    from { width:100px; }
    to { width:200px; }
  }
  div { animation: "stretch" }
  ```

  becomes

  ```css
  @keyframes animation{from{width:100px}to{width:200px}}div{animation:stretch}
  ```

* Removing quotes in attribute values (if possible)
  ```css
  p[data-tooltip="Help"] {
    color:#fff;
  }
  ```

  becomes

  ```css
  p[data-tooltip=Help]{color:#fff}
  ```

* Removing comments
  ```css
  /* Some comment */ .class { color:green; }
  ```
  becomes

  ```css
  .class{color:green}
  ```

* Removing special comments (all with `--s0`, all but first with `--s1` switch)
  ```css
  /*! Some comment */ .class { color:green; }
  ```
  becomes

  ```css
  .class{color:green}
  ```

* Removing extra `@charset` declarations and moving the first one into the beginning of a file
  ```css
  a {
    color: #f10;
  }
  @charset 'utf-8';
  b {
    font-weight: bolder;
  }
  ```

  becomes

  ```css
  @charset 'utf-8';a{color:#f10}b{font-weight:bolder}
  ```

  ```css
  @charset 'utf-8';
  div :before {
    display: block;
  }
  @charset 'utf-8';
  a {
    color: #f10;
  }
  ```

  becomes

  ```css
  @charset 'utf-8';div :before{display:block}a{color:#f10}
  ```

* Minification of units after 0 values
  ```css
  .class1 { margin:0px }
  .class2 { right:0% }
  ```
  becomes

  ```css
  .class1{margin:0}.class2{right:0}
  ```

* Minification of `font-weight`
  ```css
  .class { font-weight:bold }
  ```
  becomes

  ```css
  .class{font-weight:700}
  ```

* Minification of multiple values
  ```css
  .class1 { margin:10px 0px 10px 0px }
  .class2 { margin:0px 0px 1px 0px }
  .class3 { margin:2em 2em 2em 2em }
  ```
  becomes

  ```css
  .class1{margin:10px 0}.class2{margin:0 0 1px}.class3{margin:2em}
  ```

* Minification of fraction zeros
  ```css
  .class { margin:0.50em }
  ```
  becomes

  ```css
  .class{margin:.5em}
  ```

* Minification of `none` into `0` (where possible)
  ```css
  .class { border:none }
  ```
  becomes

  ```css
  .class{border:0}
  ```

  ```css
  .class { background:none }
  ```
  becomes

  ```css
  .class{background:0 0}
  ```

* Minification of HSL colors
  ```css
  .class { color:hsla(120,100%,25%) }
  ```

  becomes

  ```css
  .class{color:#007f00}
  ```

* Minification of RGB colors
  ```css
  .class { color:rgb(0,127,0) }
  ```

  becomes

  ```css
  .class{color:#007f00}
  ```

* Minification of long hex color into short hex colors
  ```css
  .class { color:#000000 }
  ```

  becomes

  ```css
  .class{color:#000}
  ```

* Minification of hex colors into color names
  ```css
  .class { color:#f00 }
  ```

  becomes

  ```css
  .class{color:red}
  ```

* Minification of color names into hex colors
  ```css
  .class { color:white }
  ```

  becomes

  ```css
  .class{color:#fff}
  ```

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

* Minification of IE filters
  ```css
  .class { filter:progid:DXImageTransform.Microsoft.Alpha(Opacity=80) }
  ```

  becomes

  ```css
  .class{filter:alpha(Opacity=80)}
  ```