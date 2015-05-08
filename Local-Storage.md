## Exercises

* create a list (array) of strings and store it locally
* create a function that will add to a list stored locally
* create a function that will remove an item, by index, from a list stored locally

## Final Hand-In Assignment Component

> put your HTML in `final/storage/index.php` and your js in `final/storage/storage.js`. 

* calculate and display the hours elapsed since the user first visited the site.
* you can use the code at <https://github.com/meriial/SAIT-JS/blob/master/kata/localStorage/date.js> and just complete the `hoursSinceFirstVisit()` function

## Bonus Mark (1)

> If you choose to do this, put your HTML in `final/app/index.php` and your storage js in `final/app/assets/storage.js`. Your main 'business' logic should go in `final/app/assets/app.js`.

* display a list of all stored tasks in a `<ul>`.
* each task should have a delete button
* when the user successfully submits the form, store their response in an array of objects in local storage and add it to the `<ul>` (with an appropriate animation)
* when the user deletes an item, it should be removed from the `<ul>` _and_ from local storage, also with an appropriate animation

## Bonus Mark (1)

* add a 'complete' checkbox that, when checked, gives a special class (and styling) to completed tasks
* store the 'complete' attribute along with other task attributes in local storage
