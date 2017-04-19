# How To Build From Source

If you would like to develop this CMS app further, or use it locally (on your local PC, stage env or network) as a scaffolding tool, then read below:

### Project Structure

* This project uses Brunch as a build tool to build from `src/` to `www/`
* Brunch will build two apps - a static page and a CMS addon for editing the page
* The static page is in `src/app/`, and the CMS is in `src/cms/`
* The static page and its assets are built to `www/demo/`
* The CMS is built to `www/demo/cms/`

* Look in `brunch-config.js to see the build settings.

Also see https://github.com/sc0ttj/Project/issues/34

--------------------------------------------------------

### Installation: you only need to do this once!

  - If you are on Ubuntu, you can run a simply setup script to create the whole dev environment!

  - Just open a terminal in this repo folder and run this command:

        ./setup-host-ubuntu-env.sh

  - the above command will install Vagrant, Node, NPM, Bower, Sublime, etc!
  - it will skip installation of anything already installed
  - if you already have them, you can skip this step

### Project setup and config:

  - In a terminal, still in this folder, run the following commands:

        npm install
        bower update
        vagrant up --provision

  - This will setup brunch, and a VM with a PHP-enabled web server, so you can work on this project locally.

  - Then, run the following command to build the source to `www/`

        brunch build

### Do your dev work:

  - in a terminal, run this command to auto build the app after each save:

        brunch watch

  - Open the following address in your preferred browser:

        http://localhost:8080/

  - Make a new git branch for your new feature/bugfix:

        git checkout -b my_new_branch

  - Edit the code in `src/` and save, then view in your browser

  - *If any `.tmpl` files were changed, restart `brunch watch` to recompile them!*

### Adding new dependencies:

  - Install static page deps with:   `bower install --save`
    - these end up in `www/demo/js/vendor.js`

  - Install CMS deps with:   `npm install --save`
    - these end up in `www/demo/cms/js/vendor.js`

  - Install build tool deps with:   `npm install --save-dev`
    - use this for things like brunch plugins and addons, etc

### Testing and saving:
  
##### Running Tests in the terminal:

  - Write tests in `src/test/js/tests.js`
  - Run tests in the terminal:

        npm test

  PhantomJS is required. You can install it globally with `npm install phantomjs -g`.

##### Running Tests in your browser:

  - Write tests in `src/test/js/tests.js`
  - Build source and run tests in the browser:

        npm start

  You can see the tests in the console window of your browser.
  Tests are re-run automatically each time you update any files in `/src` and save, or manually refresh the page.

  NOTE: The CMS will not use localStorage if `npm start` is running, or `npm test` was run. 
  This gives the tests a fresh page to work on.

  
##### Test Driven Development (TDD)

  Simply write tests while `npm start` is running:
  
  - Add a test then save - it'll fail. Then add some code to fix the test, save again, and see test passes in the browsers console window.
  
  As long as `npm start` is running, the browser will auto-refresh at each step and re-run your tests in the console window (dev tools/firebug, etc).


##### Device Testing:

  To view on other devices, you can run the following command:

        vagrant share --name myapp

  You (and anyone else!) can then visit the following URL on any device:

        http://myapp.vagrantshare.com


##### Saving your changes to the source:

  If the tests pass and you're happy, save to github:

        git add .
        git commit -m 'my message'
        git push origin my_new_branch