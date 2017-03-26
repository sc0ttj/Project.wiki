# Publish to Github Pages

_**Requirements: Create your own fork of this repo!**_

When you have finished creating a page using the CMS, the easiest way to publish it is to use Github Pages.

To do this, create your page using the CMS as usual. When finished, you should then:

1. Save to zip:
    - using the CMS menu, download your page as a zip, for example `my-new-page.tar.gz`

2. Add to `www/`:
    - put the zip contents in `www/`, so you have `www/my-new-page/`, etc

3. Create Github Pages branch:
    - at the command line, checkout a new, empty branch called `gh-pages`

4. Add the new folder to the `gh-pages` branch, commit and push