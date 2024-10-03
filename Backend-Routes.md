# API-Routes
* Backend uses the following api routes, each route should be proceeded with '/api'

## Users
### Get Current User:

* Method: GET
* URL: /api/auth
* Returns information about the current logged-in user or null if no user is logged in.

### Log In User:

* Method: POST
* URL: /api/auth/login
* Requires credential (email or username) and password in the request body.
* Returns user information upon successful login.

### Logout a User
* Method: GET
* URL: /api/auth/logout
* Logouts the current User 

### Sign Up User:

* Method: POST
* URL: /api/signup
* Creates a new user and logs them in.
* Requires firstName, lastName, email, username, and password in the request body.

## Movies
### Get All Movies

* Method: GET
* URL: /api/movies
* Gets all movies.

### Create a Movie

* Method: POST
* URL: /api/movies
* Creates a movie for the user.

### Updates a Current User's Custom Movie

* Method: PUT
* URL: /api/movies/:movieId
* Updates a movie for the user.

### Deletes a Current User's Custom Movie

* Method: DELETE
* URL: /api/movies/:movieId
* Deletes a movie for the user.
