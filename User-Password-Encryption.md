Both the User Login and User Sign Up needs password encryption in place. The way the app hash and store passwords via [bcrypt](https://www.npmjs.com/package/bcrypt) library is being worked out with the number of rounds to use when generating a salt. 

## Sign Up - Saving and Storing Password 

1. The form takes the user password
2. Generate a salt (String of random characters)
3. Combine the salt with the user entered password
4. Hash the combined string with a cryptographic algorithm.
5. Save the result to the database as the password and also store the salt along side.

## Log In - Fetching & Comparing Encrypted Password From The Database

1. Validate the username and fetch the hashed result and salt from the database
2. Combine the user entered password with the salt stored for that user.
3. Hash the combined string with the same cryptographic algorithm used at the time of creating user.
4. Compare the result with the stored hash.
