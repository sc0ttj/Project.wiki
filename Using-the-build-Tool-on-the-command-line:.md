# COMMANDS:

All the commands below assume you are in the root directory of this repo (where `package.json` is).

### Bunch build commands, overview:

- `brunch b`: build the source without tests included
- `brunch b --production`: build the source without tests included, minified
- `BUILD=with-tests brunch b`: build the source with tests

### Brunch watch commands, overview:

- `brunch w`: re-build the source on file changes, tests not included
- `brunch w --production`: same as above, except build ouput is minified
- `BUILD=with-tests brunch w`: re-build the source on file changes, tests included

### NPM commands:

- `npm test`:   see tests in the console or terminal (uses phantomjs) 
- `npm start`:  re-run tests in the browser console window when source files change

### Also added `.travis.yml` file:
- not yet ready, needs an Apache with PHP setup added