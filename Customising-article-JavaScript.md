Just edit `src/app/js/app.js`.

It is a CommonJS file, with a single JavaScript object:

```javascript
module.exports = {

  // methods

  init:   function () { /* stuff */ },

  myFunc: function () { /* more stuff */ },
  
  // ..etc
  
  // template JS is after the funcs..
  
  template1: {
    init: function () {},
    // ..etc
  },

  template2: {
    init: function () {},
    // ..etc
  },

  // ..etc

};
```
If your article templates need JS, it goes in `app.js`.

The `app.js` file already contains these methods (and more):

* `$` - a lightweight jQuery replacement (called `chibiJS`)
* `scrollMonitor` - enables easy management of page scrolling animations
* `init()` - loaded on page load, use it to auto start your other methods
* `cutsTheMustard()` - checks if the browser is modern (return true/false)
* `loadJS()` - manually load JavaScript files after page load
* `loadCSS()` - manually load CSS files after page load

You can optionally load in extra JavaScript modules only if the browser 'cuts the mustard'.  
See the `app.init()` method, where you can use `app.loadJS()` and `app.loadCSS()`.

See the [app.js documentation](https://github.com/sc0ttj/Project/blob/master/docs/app/js/app.js.md). 
