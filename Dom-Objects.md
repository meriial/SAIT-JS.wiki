## Exercises

### window

* log the dimensions of the `window.screen` object
* open another window and write to it
* close the window that you opened using javascript
* try closing a different window

### window.location

* change the `window.location.href` attribute
* find a method that will enable the browser to refresh

### Date

* create a date and log it
* create a date that is exactly one day before today

### Math

* use Math functions `random()` and `ceil()` to create a function that simulates rolling a six-sided die

### document

#### Inspecting

* write to the main document
* visit a few websites (Facebook? News Site?), open your console and log `document.forms`, `document.images`, `document.anchors`, `document.links`
* get an array of all the `<p>` tags on the page (HINT: use CDT console — document.get...)
* write a loop that will iterate over each found element and display its classes in the format "class1, class2, class3, ..."
* log the parent of the `li` element

#### Manipulating

* write a loop that will iterate over each found element and change its innerHTML to something else
* write a loop that will iterate over each found element and change a style property

#### Creating, Appending, Removing

* create a new `li` element, add a text node, and append it to a `ul` element
* prepend an `li` to the top of the list
* write a function that will remove the 'nth' item in a list. It should take two arguments: 'n', and the 'ul' element

## Challenge Exercises

* write a function that will animate a text element's font-size from 0 to n. You may need to use a timer. (Covered later, but you're keen, aren't you...?)
* with javascript, add an iframe to your page and try to set its dimensions so that it fills the page, essentially 'replacing' the page. Set the iframe `src` to something interesting.

## Final Assignment Hand-In Component

> put html in `final/dom/index.html` and js in `final/dom/dom.js`

* write a function that will take a `Date` object as a parameter and output a string in the format "Monday, January 3, 2015"
* using dom objects, write a function that will change the background colour of all elements of a given tag (`p`,`li`, etc) to a given colour
* using dom objects, write a function that will change the background colour of all elements with a given class to a random colour
* append a new row (`<tr>`) to a `<table>` with 3 columns
* write a function that will take an element and a class as arguments, and will add the class if it does not already exist on the element, or remove it if it does
* write a function that will take an element in the page and generate a list in the console of all of its parents. (Watch out for infinite loops!)