# API Endpoints
### session
* **`POST /api/session`** - sign in
* **`DELETE /api/session`** - sign out

### user
* **`GET /api/users`** - user information
* **`POST /api/users`** - sign up

### reviews
* **`GET /api/reviews`** - anyone can access the reviews
* **`GET /api/reviews/:review_id`** - get review by its ID
* **`POST /api/reviews`** - create a new review
* **`PATCH /api/reviews/:review_id`** - edit review information
* **`DELETE /api/reviews/:review_id`** - delete review

### classes
* **`GET /api/classes`** - anyone can access classes
* **`GET /api/classes/:classes_id`** - get show page of the ID
