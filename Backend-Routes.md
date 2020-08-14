# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
`users`
* `POST /api/users` - signup

* `GET /api/users/:id/listings/:listing_id` - returns a specific listing under the user

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`sneakers`
* `GET /api/sneakers` - returns relevant sneakers (filtered by `data` / `params`)
* `GET /api/sneakers/:id` - return sneaker by `id`

`listings`

* `GET /api/listings/sneaker/:sneaker_id/` - returns all listings for a sneaker

* `GET /api/listing/user/:user_id` - return all listing under a specific user
* `POST /api/listing/user/:user_id/` - creates a new listing for new sneaker
* `GET /api/listing/user/:user_id/:listing_id` - returns a specific listing underneath a specific user 
* `PATCH /api/listings/user/:user_id/:listing_id` - updates specific listing underneath a specific user
* `DELETE /api/listings/user/:user_id/:listing_id` - delete specific listing underneath a specific user


`shopping_cart`
* `GET /api/cart/:user_id` - return all listings in user's shopping cart
* `POST /api/cart/:user_id/:listing_id` - adds listing to user's shopping cart
* `PATCH /api/cart/:user_id/:listing_id` - updates listing (as in quantity) in user's shopping cart
* `DELETE /api/user/:id/cart/:listing_id` - deletes specified listing from shopping cart 



