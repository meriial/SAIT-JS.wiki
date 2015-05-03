## Exercises

### Gulp

* install npm
* install Gulp in your 'practice' folder
* use `gulp init` to create a package.json file
* create a Gulpfile.js file
* in a separate file, create an object named after yourself. e.g.: `var Cameron = {};`
* in another separate file, create an object named `Cameron.forms`
* create a gulp task that will concatenate the two files and place the result in `practice/js/main.js`

### Bower

* install Bower (`npm install -g bower`)
* create `bower.json` with `bower init`
* use `bower install jquery` to install jQuery
* add jQuery to Gulp script so that it gets concatenated

## Extra Fun

* use `npm install gulp-sass` to install sass, configure it to take an .scss file and process it to normal .css

## Assignment Hand-In Component

* create a Gulpfile that will take all of your scripts in `final/app/assets` and concatenate them into a single file: `final/app/js/app.js`
* install gulp-uglify and use it to minify _your_ scripts (not any vendor scripts)
* also concatenate all your 'vendor' scripts (jQuery, anything downloaded, anything install via bower) into a single `final/app/js/vendor.js`


