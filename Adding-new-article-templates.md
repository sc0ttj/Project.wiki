Templates are `.tmpl` files that contain HTML and `mustache` variables.  

- At build time, the templates are combined with JSON data to make proper HTML.  
- At run-time, the CMS allows users to add the templates to the `index.html` page.  

See the CMS config to see which elements are made editable by default.  

---

## To add a new template, follow these steps:

#### 1. Add the template file to `src/app/templates/` 

Example: **`_image-gallery.tmpl`** (note the leading underscore is required)
```html
<div class="image-gallery" data-name="image-gallery">  <!-- encase in a container -->
  <h1>{{gallery.heading}}</h1>
  <div>
    <picture>
      <img data-name="Default, 800x600" src="images/placeholder/800x600.png" alt="" />
    </picture>
    <div class="cms-editable-region"> <!-- makes child elems editable as a group -->
      <p>{{gallery.paraText}}</p>
      <p>{{gallery.paraText}}</p>
    </div>
    ...    
  </div>
</div>
```
#### 2. Add some example text data for the template to `src/app/js/page_config.json`:  

```
module.exports = {
  ...
  ...
  gallery: {
    heading:  'Example Image Gallery Heading',
    paraText: 'This is an example image description.',
  },
};
```
#### 3. Add the CSS file for the template to `src/app/css/_my-template.scss`.
You will also need to edit `src/app/css/app.scss`, and include the new file like so:  
`@import 'my-template';`

#### 4. If the template needs JavaScript, add it to `src/app/js/app.js`: 
Simply add another method to the main object in `src/app/js/app.js`, and optionally call it in  
the first method of the file, `app.init()`, or in `app.reload()`.

#### 5. Add the template to the list in the `CMS config`.  
See `src/app/templates/_cms-script.tmpl` and `src/cms/js/cms.js`.


#### 6. Add a preview image of the template to `/src/app/templates/previews/`  
Give it the same name as your template, plus a .png extension. For example, if your template is  
called `_image-gallery.tmpl`, the preview image should be called `_image-gallery.tmpl.png`  
  
  
---  
  
  
## Adding new CMS Editors for your templates

The CMS will load various popup editors, depending on which elements are clicked. Clicking images  
will load the **Image Editor**, clicking videos shows the **Video Editor** and so on.

These settings are defined in the main CMS config.  

However, other items like Google maps, `<canvas>`, `<svg>` are not yet editable by the CMS.  

If you create a template that contains a new kind of editable item (map, chart, `<audio>`),  
then you will need to tell the CMS how to make it editable.  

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

See `file_manager.js` for a really simple example of loading a CMS modal, and `image_manager.js` for  
an example that includes uploading files to the PHP backend.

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

---

## Template Tips:

* Templates should have one root element in each `.tmpl` file, meaning everything in `*.tmpl`  
  should be inside a single `<div>` or other container elem.

* The root element should have a `data-name` attribute.

* All `<source>` and `<img>` items inside `<picture>` elements should also have a `data-name` attribute. The CMS will show this as a title above the image, in its Image Editor.

* By default, the CMS will make the following elements editable on page load:
  ```h1, h2, h3, h4, p, li, picture, img, video```

* Any elements inside a container with the class `cms-editable-region` will be made editable as a group.
