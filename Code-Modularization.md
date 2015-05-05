## Exercises

### Gulp

* install npm
* install gulp globally (`npm install -g gulp`)
* create a package.json file
* install Gulp in your 'practice' folder (`npm install gulp`)
* add node_modules to your .gitignore
* create a Gulpfile.js file
* create a gulp task that will copy files from `practice/app/assets` to `practice/app/js`
* install gulp-concat
* modify your gulp task so it will concatenate the two (or more) files and place the result in `practice/app/js/main.js`
* use `npm install gulp-sass` to install sass, configure it to take an .scss file and process it to normal .css

### Bower

* install Bower (`npm install -g bower`)
* create `bower.json` with `bower init`
* use `bower install jquery` to install jQuery
* add bower_components to your .gitignore
* add jQuery to Gulp script so that it gets copied to `practice/app/js`

## Assignment Hand-In Component

* create a Gulpfile that will take all of your scripts in `final/app/assets` and concatenate them into a single file: `final/app/js/main.js`
* also concatenate all your 'vendor' scripts (jQuery, anything downloaded, anything install via bower) into a single `final/app/js/vendor.js`
* install gulp-uglify and use it to minify _your_ scripts (not any vendor scripts)
* your `final/app/js` folder should now have two files: `main.js` and `vendor.js`
* your final commit should _not_ include `node_modules` or `bower_components` directories. They should be in your .gitignore file

