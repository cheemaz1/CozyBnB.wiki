

### HTML 
***
+ `GET /` #root 

### API Endpoints 
***
### USERS
+ `GET /api/users` - returns user information of homes and for the User Search feature
+ `GET /api/users/:user_id` - user show page 
+ `POST /api/users` - sign up
### HOMES
+ `GET /api/listings` returns queried homes 
+ `GET /api/listings/:id` - returns homes
+ `POST /api/listings` - creates a home
+ `PATCH /api/listings/:id` - edit a home
+ `DELETE /api/listings/:id` - remove a home
### BOOKINGS
+ `GET /api/bookings` - show all the bookings of the user
+ `GET /api/bookings/:id` - show a specific booking
+ `DELETE /api/bookings/:id` - remove or delete a booking
### REVIEWS 
+ `GET /api/reviews` - returns relevant reviews
+ `GET /api/reviews/:id` - returns a review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - removes a review
SESSION
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

