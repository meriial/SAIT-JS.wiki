## Exercises

* create a PHP script that generates a snippet of HTML
* create a 'raw' XMLHttpRequest that fetches the snippet and appends the response to the current page
* using jQuery, append the snippet to a `<ul>`
* create a PHP script that will take a string as a $_POST variable and reverse it. Create a javascript function that will take the text of an element, send it to your PHP script, and replace the existing value with the return value.
* trigger your function with a button

## Final Assignment Hand-In Component

> put html in `final/app/index.php` and ajax functions in `final/app/assets/storage.js`

You can find server-side code to manage tasks here: <https://github.com/meriial/SAIT-JS/blob/master/kata/ajax/tasks/tasksDb.php>. You will still need to create an 'endpoint'. Recall the example from class, here: sait-cameron -> practice -> app -> tweets -> tweetsDb.php 

Be sure to test out the server-side code before the end of the course.

* create a boolean variable `var connected`
* if connected is true...
* - retrieve your list of tasks from the server. Create a 'tasks.php?action=get' script to do this.
* - save tasks to the server. Create a 'tasks.php?action=save&...' to do this.
* - delete tasks from the server. Create a 'tasks.php?action=delete&...' to do this.
* if connected is false...
* - continue to use local storage from previous exercise
