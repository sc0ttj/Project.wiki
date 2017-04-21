# Publish to Github Pages

NOTE: This requires you have a github account and know how to use `git`.

When you have finished creating a page using the CMS, the easiest way to publish it is to use Github Pages.

To do this, create your page using the CMS as usual. When finished, you should then:

1. Save to zip:
    - using the CMS menu, download your page as a zip, for example `my-new-page.tar.gz`

2. Put the zip contents in a folder in your repo directory, so you have `./my-new-page/`, etc

3. Create Github Pages branch:
    - at the command line, checkout a new, empty branch called `gh-pages` (NOTE: this can be in any repo you wish to host your pages, not only a clone or fork of this repo)

4. Add the new folder to the `gh-pages` branch, commit and push

Your page will then be available to view online at `http://user.github.io/repo/your-page/`

## Examples
  
The following example article has been created using the CMS, and published using the methods above:
  
https://sc0ttj.github.io/Project/trump-story/

## Other services

You could also use static-site hosting services like [Netlify](https://www.netlify.com/) - which will host static pages for free, and even gives you free SSL, if you setup your domain in your [Netlify](https://www.netlify.com/) account.

Here is the same example trump story hosted on Netlify:

http://example-trump-story.netlify.com/
