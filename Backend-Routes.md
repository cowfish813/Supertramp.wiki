# HTML
* GET / StaticPagesController#root
____________________
# API Endpoints


SESSION
* POST/api/session = logIn
* DELETE/api/session = Log Out

USERS
* Post/api/users

LISTINGS
* POST/api/listings = create listing
* GET/api/listings = return listings index
* GET/api/listings/:id = show listing
* PATCH/api/listings/:id = updates listing
* DELETE/api/listings/:id = delete listing

BOOKINGS
* POST/api/listings/:listings_id/bookings = creates booking
* DELETE/api/listings/:listings_id/bookings/:id = deletes booking
* GET/api/listings/:listings_id/bookings/:id = shows 1 booking
* PATCH/api/listings/:listings_id/bookings/:id = updates booking


REVIEWS
* POST/api/listings/:listings_id/reviews = create review
* PATCH/api/listings/:listings_id/reviews/:id = updates review
* DELETE/api/listings/:listings_id/reviews/:id = delete review

PHOTOS
* POST/api/listings/:listings_id/photos = create photos
* GET/api/listings/:listings_id/photos/:id
* DELETE/api/listings/:listings_id/photos/:id = delete photos

SEARCH
* GET/maps.googleapis.com/maps/api/js?key=YOUR_API_KEY = googlemap api w/ locations marked