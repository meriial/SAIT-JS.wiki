## Exercises

### Events

* call a function defined in a file loaded _after_ this one
* load jQuery to your page
* create an `onLoad` handler, call a function that was defined in a file loaded _after_ this one from the handler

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

* Rewrite your event code to use jQuery event handlers (be sure to commit your changes before starting this step)
* All of your code should only execute within the jQuery `onLoad` handler
* create a list of items, each with a unique id attribute and a delete button. When the user clicks 'Delete', confirm that they are sure, and then fade out the item. When the fade out is complete, remove it. After removing it, log that the item with that id was removed. 
