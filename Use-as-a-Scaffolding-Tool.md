# Use as a Scaffolding Tool

This is a use case for developers - to use this repo as an in-house scaffolding tool.

This means you would deploy a new copy of the CMS for each article or webpage you wanted to make.

You would build the CMS from source using Brunch, then upload the CMS to a local stage environment or network address.

Your fellow team members/employees would use the uploaded CMS at the given URL to create their page or article.

The page could then be saved to zip using the CMS, and the contents of those zips can be uploaded to a live server, or wherever you want the page to be publicly available.

In summary, follow the following steps:

1. Clone this repo locally, and run `npm install; bower update; vagrant up --provision;`

2. Run `brunch b`, and then upload contents of `www/demo/` to a private or local URL, such as `http://stage.mysite.com/my-page/`

3. Give the URL and passwd (demo) to the person creating the page.

4. When the page is created, they should save to zip

5. Finally, upload the zip contents to your live website, such as `http://mysite.com/my-page/`

##The benefits

Doing it the 'scaffolding' way (building a new copy of the CMS for each page you create) has a couple of benefits:

1. You can customise the CMS before each deployment, building it with custom options and templates.

2. Uploading multiple instances of the CMS to multiple URLs is by far the easiest way to organise making lots of pages at the same time using this software.

3. The whole CMS package is tiny (less than 100k for each installation of it), and the only requirements are that you upload it to its own folder on a PHP enabled webserver.

4. As a dev, you can sit back until the page is finished, then you simply check the finished page, then upload to live if its OK.

## Easy creation of new pages

By default this repo will take `src/_extras/home.php` and build it to `www/index.php`.

Visit that file at `http://localhost:8080/index.php` to see an example of a very easy way to setup a new page deployment process, which includes a basic login system for each page created.

Ad a dev, if you use the default PHP setup in this repo, you don't even need to create new pages for your team, they can just do it themselves.

