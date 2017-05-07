## The source files

The article stylesheets are in 
* `src/app/css/`
* `src/app/vendor/`.  

### Vendor CSS

* The vendor CSS uses Normalize.css, and then Skeleton.css on top.  
* These provide the basic typography, spacing, and so on.
* Try not to overwrite the styles in the vendor CSS in other files,  
you should update the vendor CSS as needed instead

### Article CSS

* The main article styles are in `src/app/css/app.scss`.  
* This `app.scss` file imports the partials in the same dir, which  
begin with _  and are combined into the final `app.css` at build time.
* Many of the CSS partials are related to templates in `/src/app/templates/`

## The articles on page load

* The articles load the vendor CSS first, then `app.css` on top.  
* You can use the `loadCSS()` method in `src/app/js/app.js` to load  
CSS files in dynamically after page load.


## Support for non-JavaScript browsers

* You should remember that your users browser might not support JavaScript!  
* Design your styles to work without it - simple, vertical layouts work best.  
Use basic HTML4, CSS2 and check the article in older, non JS browsers.
* After making sure non-JS browsers look OK, you can apply the JavaScript-only styles.  
* To apply CSS only on JavaScript enabled browsers, just wrap your styles in a `.js` class:
```scss
.js {
  .my-js-only-styles { /* only JavaScript enabled browsers get these styles */ }
}
```

## Enhanced styles for modern browsers

* If the users browser is a modern, decent one (IE9 and later) it will get  
the `.html5` class added to `<body>`, which enables additional styles. 
* Look in `src/app/css/_animations.scss` for an example on how to do this  
(you basically wrap your CSS in a `.html5` class):
```scss
.html5 {
  .my-styles-for-modern-browsers { 
    /* only modern browsers get these styles */ 
  }
}
```
