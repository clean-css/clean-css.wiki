**Work In Progress**

### Basic Optimizations
* Removal of trailing semicolon `;`
  ```css
  .class {
      color: green;;
  }
  ```
  
  becomes
  
  ```css
  .class{color:green}
  ```

* Removal of whitespace/empty lines
  ```css
  body {
  
      padding-top: 0;
      
  }
  
  
  h1,
  
  h2 {
      font-weight: 500;
  }
  ```
  
  becomes
  
  ```css
  body{padding-top:0}h1,h2{font-weight:500}
  ```