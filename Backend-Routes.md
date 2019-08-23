### HTML
* GET / StaticPagesController#root
### API Endpoints
#### users
* POST /api/users - sign up
#### session
* POST /api/session - log in
* DELETE /api/session - log out
#### listings
* GET /api/listings - returns relevant listings (filtered by data/params)
* GET /api/listings/:id - returns listings
* POST /api/listings - creates a listing
* PATCH /api/listings/:id - edit a listing
* DELETE /api/listings/:id - remove a listing
#### likes
* POST /api/listings/:listing_id/likes - like a listing
* DELETE /api/listings/:listing_id/likes - unlike a listing