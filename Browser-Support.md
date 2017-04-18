## The CMS:

**Use a modern browser, such as Chrome or Safari. Firefox does not work well.**

The CMS uses `contenteditable` which is buggy and weird, and is supported differently by each browser. The CMS page editing features work much better in Webkit-based browsers (Chrome, Safari, others) than Gecko-based browsers.

## The Pages Built by the CMS:

**Should work on any browser. But doesn't.. Firefox and IE have issues.. See Issues page**

The pages built by the CMS (the ones that get bundled into a .tar.gz) should have good browser support as the templates included should: 

- be responsive to any screen size
- need only HTML4 and CSS2 for the core experience
- progressive enhancement when HTML5 and JavaScript are supported

## So far the CMS has been tested in:

- Chrome 54 (Ubuntu Linux and MacOS El Capitan)
- Firefox 51.01 (Ubuntu Linux)
- Safari (MacOS El Capitan)
- Chrome 55 (Android 6)
- iPhone 4 (Safari and Google Browser)

It did not work well in Firefox (deleting stuff with `contenteditable` is buggy) or on the iPhone 4 (some menu buttons didn't work, couldn't test further)