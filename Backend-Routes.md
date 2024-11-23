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

###  Gets specific movie details

* Method:GET
* URL: /api/movies/:movie_id
* Gets specific movie details.

### Adds a movie from API fetch

* Method: POST
* URL: /api/movies
* Post a movie and adds it.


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


##Collections
### Get All Collections For Current User

* Method: GET
* URL: /api/collections
* Gets all collections.

### Get All Collections For Current User

* Method: GET
* URL: /api/collections/search
* Get all collections by that query.

### Get Specific Collection Details For Current User

* Method: GET
* URL: /api/collections/:collection_id
* Gets Specific Collection Details.

### Create A Collection

* Method: POST
* URL: /api/collection
* Creates a collection for the user.

### Updates a Current User's Collection

* Method: PUT
* URL: /api/collection/:collection_id
* Updates a Current User's Collection

### Deletes a Collection

* Method: DELETE
* URL: /api/collection/:collection_id
* Deletes a Collection for the user.

## Movies In A User's Collection

### Add a movie to A Collection
* Method: POST
* URL: /api/collection/:collection_id
* Gets All Movies that are part of a List for the user.

### Remove a Movie from a Collection
* Method: DELETE
* URL: /api/collection/:collection_id/movies/:movieId
* Remove a Movie from a Collection for the user.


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

## Customs
### Get All Current Users Movies

* Method: GET
* URL: /api/customs
* Gets all customs.

### Create a Custom

* Method: POST
* URL: /api/customs
* Creates a custom for the user.

### Updates a Current User's Review

* Method: PUT
* URL: /api/custom/:custom_id
* Updates a Custom for the user.

### Deletes a Current User's Custom

* Method: DELETE
* URL: /api/custom/:custom_id
* Deletes a Custom for the user.


## Genres
### Get All Genre's by type when Searched

* Method: GET
* URL: /api/customs/genres/search
* Gets all genres by genre type.




