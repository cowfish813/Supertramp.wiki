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
* POST/api/listings/:listingsId/bookings = creates booking
* DELETE/api/listings/:listingsId/bookings/:id = deletes booking
* GET/api/listings/:listingsId/bookings/:id = shows 1 booking
* PATCH/api/listings/:listingsId/bookings/:id = updates booking


REVIEWS
* POST/api/listings/:listingsId/reviews = create review
* PATCH/api/listings/:listingsId/reviews/:id = updates review
* DELETE/api/listings/:listingsId/reviews/:id = delete review

PHOTOS
* POST/api/listings/:listingsId/photos = create photos
* GET/api/listings/:listingsId/photos/:id
* DELETE/api/listings/:listingsId/photos/:id = delete photos

SEARCH
* GET/maps.googleapis.com/maps/api/js?key=YOUR_API_KEY = googlemap api w/ locations marked