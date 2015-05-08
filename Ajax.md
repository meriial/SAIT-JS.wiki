## Exercises

* create a PHP script that generates a snippet of HTML
* create a 'raw' XMLHttpRequest that fetches the snippet and appends the response to the current page
* using jQuery, append the snippet to a `<ul>`
* create a PHP script that will take a string as a $_POST variable and reverse it. Create a javascript function that will take the text of an element, send it to your PHP script, and replace the existing value with the return value.
* trigger your function with a button

## Final Assignment Hand-In Component

> put html in `final/app/index.php` and ajax functions in `final/app/assets/storage.js`. Your ajax 'endpoint' should be in `final/app/tasks/index.php` along with your `tasksDb.php`.

You can find server-side code to manage tasks here: <https://github.com/meriial/SAIT-JS/blob/master/kata/ajax/tasks/tasksDb.php>. You will still need to create an 'endpoint' and put it in `final/app/tasks/index.php`. Recall the example from class, in [my bitbucket repository](https://bitbucket.org/cfalken/sait-cameron): sait-cameron -> practice -> app -> tweets -> index.php 

Be sure to test out the server-side code before the end of the course.

* - put a `sleep(5)` instruction in your `final/app/index.php` to simulate a slow connection
* - retrieve your list of tasks from the server and display them in a `<ul>`. 
* - Create a 'tasks/index.php?action=get' script to do this.
* - When the user successfully submits their form, save tasks to the server and add the task to the `<ul>`, without refreshing the page. 
* - Create a 'tasks/index.php?action=save&...' to do this.
* - For each `<li>` create a delete button. When clicked the item is removed from the `<ul>` and deleted on the server.
* - Create a 'tasks/index.php?action=delete&...' to do this.
