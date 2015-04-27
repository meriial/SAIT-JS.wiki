## Notes

An excellent resource for determining the browser availability of different features: <http://caniuse.com/>

## Exercises

* Download VirtualBox
* Download a virtual image with IE8 from <https://www.modern.ie>
* Browse to your XAMPP using IE8
* Confirm that you can browse to your localhost in IE8
* Download modernizr.js and add it to your Gulpfile concatenation script
* Use modernizr to detect the use of the `hidden` attribute and if not available, add a `hidden` class that will `display:none` the element 

## Final Assignment Hand-In Component

> put html in `final/modern/index.html` and _final, concatenated_ js in `final/modern/modern.js`.

* use Modernizr to check if a browser supports the ‘required’ attribute, and if it doesn’t write a function that mimics it
* use Modernizr to check if the pattern attribute is supported and use it to validate a postal code, fallback to your javascript validation handler
* use Modernizr to check if a browser supports the ‘date’ input and adds a datepicker (jQueryUI or Bootstrap) if it doesn't
