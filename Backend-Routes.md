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

## Followers
### Get All the Followees of the Current User

* Method: GET
* URL: /api/followees
* Gets all followees for Current User.

### Follow another User
* Method: POST
* URL: /api/followees/:followeeId
* Follow Another User

### Unfollow another User
* Method: DELETE
* URL: /api/followees/:followeeId
* Unfollow Another User.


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

## Favorites
### Get Favorite Movies

* Method: GET
* URL: /api/favorites
* Gets all favorites of Current User.

### Add a favorite Movie

* Method: POST
* URL: /api/favorites
* Adds a movie to favorites for User.


### Removes a Current User's Favorite Movie

* Method: DELETE
* URL: /api/favorites/:movieId
* Removes a movie for the user from current favorites.


## Watchlist
### Get All Movies In Watchlist

* Method: GET
* URL: /api/watchlist/current
* Gets all movies.

### Add a Movie to Watchlist

* Method: POST
* URL: /api/watchlist
* Creates a movie for the user.

### Movie In Watchlist Updates

* Method: PUT
* URL: /api/watchlist/:movieId
* Updates a movie in watchlist as Watched or not Watched.

### Deletes a Movie From Current User's Watchlist

* Method: DELETE
* URL: /api/watchlist/:movieId
* Deletes a movie for the user.


## Lists
### Get All Lists For Current User

* Method: GET
* URL: /api/lists
* Gets all lists.

### Create A List

* Method: POST
* URL: /api/lists
* Creates a list for the user.

### Updates a Current User's List

* Method: PUT
* URL: /api/list/:listId
* Updates a Current User's List

### Deletes a List

* Method: DELETE
* URL: /api/list/:listId
* Deletes a List for the user.

## Movies In A User's List

### Get All Movies to A List
* Method: POST
* URL: /api/list/:listId/movies
* Gets All Movies that are part of a List for the user.

### Add Movie to A List
* Method: POST
* URL: /api/list/:listId/movies
* Add a Movie to a List for the user.

### Remove a Movie from a List
* Method: POST
* URL: /api/list/:listId/movies/:movieId
* Remove a Movie from a List for the user.


## Reviews
### Get All Reviews

* Method: GET
* URL: /api/reviews
* Gets all reviews.

### Create a Review

* Method: POST
* URL: /api/reviews
* Creates a review for the user.

### Updates a Current User's Review

* Method: PUT
* URL: /api/reviews/:reviewId
* Updates a Review for the user.

### Deletes a Current User's Review

* Method: DELETE
* URL: /api/reviews/:reviewId
* Deletes a Review for the user.




