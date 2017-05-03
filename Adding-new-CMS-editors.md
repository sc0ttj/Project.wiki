## Intro

The CMS will load various popup editors, depending on which elements are clicked.  
Clicking images will load the **Image Editor**, clicking videos shows the **Video Editor** and so on.

However, other media items like maps, `<canvas>`, `<svg>`, etc, are not yet editable by the CMS.  

These settings are defined in the main CMS config.  

If you create a template that contains a new kind of media item (map, chart, `<audio>`),  
then you may need to tell the CMS how to make it editable.  

The first option is simply adding a new HTML element or class name to the `editableItems` list in the CMS config; This will apply `contenteditable` to the item when the CMS loads.

For simple items, like text elements, this will work fine.  

However, for media elements and complex items like Google maps, a custom editor will be required.

## Adding new CMS Editors for your templates

How you implement new CMS features is up to you, but it will likely involve the following steps:  

#### 1. Add a new element or property to the `CMS config`:
Add an HTML element or class name to the list of editable items, or create a new property:  
```javascript
  ...
  /* select chart elements on the page */
  chartSelector : ".chart, .my-charts",
}
```
#### 2. Add a new CMS JavaScript module in `src/cms/js/modules/`:
Make a CommonJS module, that uses `module.exports` to export a function or object.  

This file will load the interface through which users edit the template contents.  

Here is a very minimal example:
```javascript
var self; // register a persistent 'self' var 

module.exports = {

  // this `init` func will be loaded by src/cms/js/cms.js
  init: function () { 
    // make self refer to this module
    self = this; 
    // make charts load the editor when clicked
    $(cms.config.chartSelector).on('click', self.loadUI);
  }, 

  // contents of our popup modal (the interface for editing the charts)
  HTML: '<div> ... <button class="chart-save-btn"></button></div>',

  // load the popup 'Chart Editor' modal
  loadUI: function () { 
    // setup the editor popup
    cms.modal.create({
      title: 'Chart Editor',
      contents: self.HTML
    });
    // load the editor popup
    cms.modal.show();
    // modal popup loaded, add event handlers
    self.addEvents();
  },

  addEvents: function () { 
    // add event handlers for modal UI here
    $('.chart-save-btn').on('click', self.myFunc);
  },

  myfunc: function () { 
    /* do stuff */
  },

  // more funcs here...

};
```
See `file_manager.js` for a really simple example of a CMS module, and also   
`image_manager.js` for an example that includes uploading files to the PHP backend.

#### 3. Include your new CMS module in `src/cms/js/cms.js`:
You will need the CMS to `require` your module, then to load its `init()` method.  

Look in `src/cms/js/cms.js` for examples of how the other modules are loaded using `require()`,  
then add your new module too in the same way.

#### 4. Add any CSS your JavaScript module needs in `src/cms/css/main.scss`:
Either add your CSS to the `main.scss` file, or create a partial file called `_module-name.scss`  
(with a leading underscore). then include it in the `main.scss` file like so:  
```scss
@import 'module-name';
```

#### 5. Update other modules to play nice (if needed). This might include:
* `src/cms/js/modules/ui-editor.js`, to add a menu button for the new editor
* `src/cms/js/modules/page-editor.js`, to better integrate with the inline page editing
* `src/cms/js/modules/export-manager.js`, to clean up template HTML on page export
* `src/cms/js/modules/vocab-editor.js`, to include your template in translation files
* `src/cms/js/modules/translation-manager.js`, to make sure your templates get translated