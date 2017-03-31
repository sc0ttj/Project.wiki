## About this software

This is a content management system (CMS), in the form of a web app.

The CMS is mobile first, responsive, HTML5, JS, lightweight, fast.

You use the CMS in the browser, it works a lot like MS Word or similar:

    - just click on an area and start typing. 
    - highlight text to edit the styling
    - click on images and videos to replace with other files
    - and so on.

The CMS lets you build nice, newsy style webpages, and then save them to zip.
You can even create translated versions of your pages.

The pages built by the CMS have good support for non-JS browsers, mobile, etc, and should work nicely on almost any device.

## CMS Requirements

- A web server with Apache 2 and PHP 5.5 or newer

#### Optional requirements

- PHP-GD and ImageMagick installed on the webserver

## Installation of CMS:

1. download the latest release: [HERE](https://github.com/sc0ttj/Project/releases)

2. Upload the contents of the zip to a folder on a PHP enabled webserver.

3. That's it!

Now just visit the URL where you uploaded it, and login with the password 'demo'.

You can then start editing your page:

Click on any text, image or video on the page, or on the CMS Menu in the top-right. Then start adding new sections to your page, editing content, uploading images, videos, etc.

## Why Use it

The difference between this and many other WYSIWYG editors:

- focused on producing scalable, performant, news article style pages
- tries to be mobile first: the editor itself is very lightweight
- only specific items within pre-defined templates can be changed 
- prevents bad markup, prevents UX decisions being made by non-UX people
- keeps the pages created by this CMS consistently styled and with great layouts

## What can the CMS build?

It builds performant static webpages, with very clean, semantic markup, and decent cross-browser support.

All pages built by the CMS feature:

- responsive, mobile first, progressive enhancement
- lightweight, minimalist CSS, easy to customise
- great support for non-JS browsers like Opera Mini
- great support for older browsers through shims and polyfills
- very SEO friendly
- cut the mustard technique
- very small filesize, few network requests
- uses `Chibi.js` as jQuery like `$` 
- uses `ScrollMonitor.js` for scroll events 

NOTE: Currently (as of v1.1.1) the pages built by the CMS have lots of issues in IE9, are unusable in IE8, and have a few issues in FF.