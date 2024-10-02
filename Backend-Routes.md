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