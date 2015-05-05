## Exercises

* create a PHP script that generates a snippet of HTML
* create a 'raw' XMLHttpRequest that fetches the snippet and appends the response to the current page
* using jQuery, append the snippet to a `<ul>`
* create a PHP script that will take a string as a $_POST variable and reverse it. Create a javascript function that will take the text of an element, send it to your PHP script, and replace the existing value with the return value.
* load a snippet of HTML from your server `onHover` using `$.get()`
* submit data using `$.post()` `onClick`

## Final Assignment Hand-In Component

> put html in `final/app/index.php` and ajax functions in `final/app/assets/storage.js`

You can find server-side code to manage tasks here: <https://github.com/meriial/SAIT-JS/tree/master/kata/ajax>. 

Be sure to test out the server-side code before the end of the course.

* create a boolean variable `var connected`
* if connected is true...
* - retrieve your list of tasks from the server. Create a 'getTasks.php' to do this.
* - save tasks to the server. Create a 'saveTasks.php' to do this.
* - delete tasks from the server. Create a 'deleteTasks.php' to do this.
* if connected is false...
* - continue to use local storage from previous exercise

Also...

* create a PHP script that will accept a message in a $_POST variable and write it to a 'js.log' file
* create a JS function that will take a message as an argument and 'hit' the server side script with it, thereby logging the message server-side