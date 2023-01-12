# API Endpoints
### session
* **`POST /api/session`** - sign in
* **`DELETE /api/session`** - sign out

### user
* **`POST /api/users`** - sign up

### reviews
* **`GET /api/reviews`** - anyone can access the reviews
* **`GET /api/reviews/:review_id`** - get review by its ID
* **`POST /api/reviews`** - create a new review
* **`PATCH /api/reviews/:review_id`** - edit review information
* **`DELETE /api/reviews/:review_id`** - delete review

### groups
* **`GET /api/groups`** - anyone can access classes
* **`GET /api/groups/:groups_id`** - get show page of the ID
* **`POST /api/groups/:groups_id`** - add class 
* **`PATCH /api/groups/:groups_id`** - update class
* **`DELETE /api/groups/:groups_id`** - delete class 

### reservations
* **`GET /api/reservations`** - create reservation only if logged in
* **`GET /api/reservations`** - get reservation
* **`POST /api/reservations`** - add reservation 
* **`DELETE /api/reservations`** - delete reservation 

### clubs
* **`GET /api/clubs`** - grabs all the club locations in SF



