## Intro

The CMS will load various popup editors, depending on which elements are clicked.  
Clicking images will load the **Image Editor**, clicking videos shows the **Video Editor** and so on.

These settings are defined in the main CMS config.  

However, other items like Google maps, `<canvas>`, `<svg>` are not yet editable by the CMS.  

If you create a template that contains a new kind of editable item (map, chart, `<audio>`),  
then you will need to tell the CMS how to make it editable.  

## Adding new CMS Editors for your templates

How you implement new CMS features is up to you, but it will likely involves the following steps:  

#### 1. Add a new element or property to the `CMS config`:
Add a new HTML element or class name to the list of editable items, or create a new property such as  
```
  /* select chart elements on the page */
  chartSelector : ".chart, .google-chart",
},
```
#### 2. Add a new CMS JavaScript module in `src/cms/js/modules/`:
Make a CommonJS module, that uses `module.exports` to export a function or object.  

This file will load the interface through which users edit your template contents.  

See `file_manager.js` for a really simple example of loading a CMS modal, and  
`image_manager.js` for an example that includes uploading files to the PHP backend.

#### 3. Update the main CMS file, `src/cms/js/cms.js`, to include your new editor:
You will need the CMS to `require` your module, then to load its `init()` method.  

Look in `src/cms/js/cms,js` for examples of how the other modules are loaded using `require()`,  
then and add your new module too in the same way.

#### 4. Add any CSS your JavaScript module needs in `src/cms/css/cms.scss`:
Either add your CSS to the main `cms.scss` file, or create a partial file called `_module-name.scss`  
(with a leading underscore). then include it in the main `cms.scss`file like so:  
`@import 'module-name';`

#### 5. You may need to edit other modules to play nice with you new template. This includes:
* updating `src/cms/js/modules/page-editor.js` to allow better inline editing of your template
* updating `src/cms/js/modules/export-manager.js` to clean up HTML
* updating `src/cms/js/modules/vocab-editor.js` to include your template in translations