## Exercises

### Getting Started

* load jQuery to your page, you can link to the CDN here: <https://code.jquery.com/>
* call your main script function from the jQuery onLoad event handler

### Selecting

* use the `/kata/jquery/selecting.html` page from [this repo](https://github.com/meriial/SAIT-JS/blob/master/kata/jquery/selecting.html)
* using `$().css()` to change a css style, select the following
* - the 2nd item in every _inner_ ul
* - the 3rd item in the first _inner_ ul
* - odd number items in the _outer_ ul
* - demonstrate 5 additional selectors from <http://api.jquery.com/category/selectors/>. Create more html if necessary.

### Manipulating and Traversing

* starting at some point in your HTML, use 5 different traversal methods found here: <http://api.jquery.com/category/traversing/> to familiarize yourself with the possibilities
* in addition to changing your selection with `$().css()`, create a snippet of HTML with jQuery and insert it using the following methods: append, prepend, before, after. You can find more manipulation methods at <http://api.jquery.com/category/manipulation/>
* toggle an `error` class `onClick` for a text input
* toggle an `error` class `onClick` for the parent of a text input
* use `$().each()` to add an `error` class to all `li`s of a `ul`
* use `$().addClass()` to achieve the same effect

### Events

* re-implement your handlers (`onClick`, `onHover`, `onKeyPress`, `onBlur`, `onChange`) from the 'Events' section using jQuery
* use `$().on('click', ...) to achieve the same effect
* implement an `onHover` handler that logs the position of the mouse

### Animating

* fade out and remove a `ul` item `onClick`
* fade in an item to a `ul` when you click an 'Add Button'
* create 3 animations, each animating a different css property `onClick`. At least one animation should involve position.

## Challenge Exercises

* create a button that, when pressed, will disable all the elements in a form. When it's pressed again, the form will be re-enabled.
* for the exercises on 'Selecting', create a button titled 'next' with an `onClick` handler that will rotate through each selection task, undoing the changes to the previous selection before applying them to the next


## Hand-In Assignment Component

> put html in `final/jquery/index.html` and js in `final/jquery/jquery.js`

* copy your event code from 'Events' to the jquery folder. Rewrite it to use jQuery event handlers
* All of your code should only execute within the jQuery `onLoad` handler
* create a `ul` or `table` of items, each with a unique id attribute and a delete button. When the user clicks 'Delete', confirm that they are sure, and then fade out the item. When the fade out is complete, remove it. After removing it, log that the item with that id was removed.
* create an 'Add' button at the bottom of your list, when clicked it will add another row of data to the list, using a `slideDown` effect. Make sure that the 'delete' button on these new rows still works.

## Bonus Mark (1)

* create a 'tooltip' function that displays an absolutely position div of content above any element with a 'tooltip' class when the user hovers above it. The content should come from the element's `data-tooltip` attribute.

