## Intro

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
#### 2. Add some example text data for the template to `src/app/js/page_config.js`:  

```javascript
module.exports = {
  ...
  ...
  },
  // my new template data below
  "gallery": {
    "heading":  "Example Image Gallery Heading",
    "paraText": "This is an example image description.",
  },
};
```
#### 3. Add the CSS file for the template to `src/app/css/_my-template.scss`.
You will also need to edit `src/app/css/app.scss`, and include the new file like so:  
```scss
@import 'my-template';
```

#### 4. If the template needs JavaScript, add it to `src/app/js/app.js`: 
Simply add another method to the main object in `src/app/js/app.js`:  

**The end of `src/app/js/app.js`:**
```javascript
  }, // end of previous template object
  myTemplate:  {
    init: function () {
      // do stuff to your template.. a basic jQuery replacement 
      // called ChibiJS is available as $
    },
  },
};
```
Then, optionally, call it in the first method of the file, `app.init()`, or in `app.reload()`:

**The `init()` function of `src/app/js/app.js`**
```javascript
  init: function() {
      ...
      ...
      this.video.init();
      this.myTemplate.init(); // our new template
    }
  },
```

See `app.js` for more complex examples which use `ScrollMonitor` to handle scroll-based animations.

#### 5. Add a preview image of the template to `/src/app/templates/previews/`  
Give it the same name as your template, plus a .png extension. For example, if your template is  
called `_image-gallery.tmpl`, the preview image should be called `_image-gallery.tmpl.png`  
  
#### 6. Add the template to the list in the `CMS config`.  
The CMS still won't use the template until it is added to the CMS config.  
Add it to the lists of templates in `src/app/templates/_cms-script.tmpl` and `src/cms/js/cms.js`.


#### DONE :)  
---  
  
## Template Tips:

* Templates should have one root element in each `.tmpl` file, meaning everything in `*.tmpl`  
  should be inside a single `<div>` or other container elem.

* The root element should have a `data-name` attribute.

* ALL `<source>` elements in responsive image (`<picture>`) elements **MUST** use this syntax:
```html
<source data-name="[title for CMS editor UI]" media="([your media query])" srcset="images/[path to image]">
```
But replace the stuff in square brackets with your actual data. Example:  
```html
<source data-name="Low res (1024x768)" media="(min-width: 1024px)" srcset="images/1024x768.png">
```

* All `<source>` and `<img>` items inside `<picture>` elements should have a `data-name` attribute. The CMS will show this as a title above the image, in its Image Editor.

* By default, the CMS will make the following elements editable on page load:
  ```h1, h2, h3, h4, p, li, picture, img, video```

* Any elements inside a container with the class `cms-editable-region` will be made editable as a group.

---

## Also see 
* [Customising article JavaScript](https://github.com/sc0ttj/Project/wiki/Customising-article-JavaScript)
* [Customising article styles](https://github.com/sc0ttj/Project/wiki/Customising-article-styles)
* [Adding new CMS editors](https://github.com/sc0ttj/Project/wiki/Adding-new-CMS-editors)

---