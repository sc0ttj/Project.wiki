## COMMANDS:

All commands below should be run in the root dir of this repo (where `package.json` is).

They compile the source files in `src/` into the output dir.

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

### Notes

- the contents of `src/` will compile to `www/demo`, with some custom changes during build time. See `brunch-config.js` to see what happens at build time.