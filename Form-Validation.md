## Exercises

* create a form with two text inputs, a checkbox and a dropdown (`<select>`)
* create a function that fires 'onSubmit' for a form and logs all of the inputs and their values
* create a function that tests if a text input is empty, and if the checkbox was checked
* create a function that tests if a text input matches a 'valid name' regular expression (first letter uppercase, all others lowercase, no spaces, only letters)

## Final Assignment Hand-In Component

> put html in `final/app/index.php` and your validation functions in `final/app/assets/validation.js`. Your main 'business' logic should go in `final/app/assets/app.js`.

* create form with 3 text fields: 'account', 'tweet', 'created_date' and a submit button
* create a counter that displays the number of available characters remaining for tweets. (Tweets can have up to 140 characters.)
* create the following validation handlers: required, validAccount (must start with '@', otherwise alphanumeric), validTweet (checks for length), validDate (format 'YYYY-MM-DD')
* prevent a form from submitting unless all the fields validate
* validate fields 'onBlur' as well as 'onSubmit'
* wrap inputs in a 'form-group' div. Add an error class and message to fields that don't validate. 

> put html in `final/app/password.php` and js in `final/app/assets/password.js`

* create a password field
* display a message, as the user types the password, that displays 'Weak', 'OK', 'Strong' depending on your criteria