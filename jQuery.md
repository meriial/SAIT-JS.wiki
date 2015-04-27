## Exercises

### Events

* call a function defined in a file loaded _after_ this one
* load jQuery to your page
* create an `onLoad` handler, call a function that was defined in a file loaded _after_ this one from the handler
* implement the following handlers: `onClick`, `onFocus`, `onBlur`, `onChange`, `onHover`, `onKeyPress`
* use `$().click()` to create a click handler
* use `$().on('click', ...) to achieve the same effect
* implement an `onHover` handler that logs the position of the mouse

### Selecting

* copy/paste `selecting.html`
* practice selecting using `$().css()`

### Manipulating and Traversing

* toggle an `error` class `onClick` for a text input
* toggle an `error` class `onClick` for the parent of a text input
* use `$().each()` to add an `error` class to all `li`s of a `ul`
* remove an item `onClick`

### Animating

* fade out an item `onClick`
* add an item to a `ul` when you click an 'Add Button'

## Hand-In Assignment Component

> put html in `final/jquery/index.html` and js in `final/jquery/jquery.js`

* Rewrite your event code to use jQuery event handlers (be sure to commit your changes before starting this step)
* All of your code should only execute within the jQuery `onLoad` handler
* create a `ul` or `table` of items, each with a unique id attribute and a delete button. When the user clicks 'Delete', confirm that they are sure, and then fade out the item. When the fade out is complete, remove it. After removing it, log that the item with that id was removed.
* create an 'Add' button at the bottom of your list, when clicked it will add another row of data to the list, using a `slideDown` effect. Make sure that the 'delete' button on these new rows still works.
* create a 'tooltip' function that displays an absolutely position div of content above any element with a 'tooltip' class when the user hovers above it. The content should come from the element's `data-tooltip` attribute.

