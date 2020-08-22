# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
`users`
* `POST /api/users` - signup

* `GET /api/users/:id/listings/` - returns the users listing index

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`sneakers`
* `GET /api/sneakers` - returns relevant sneakers (filtered by `data` / `params`) (index)
* `GET /api/sneakers/:id` - return sneaker by `id` (show)

`listings`

* `GET /api/sneaker/:sneaker_id/listings` - returns all listings for a sneaker (index)
* `GET /api/listings/:id` - returns specific listing (show)

`shopping_cart`
* `GET /api/cart/:id` - return all listings in user's shopping cart
* `POST /api/listings/:listing_id/cart/:id/` - adds listing to user's shopping cart
* `PATCH /api/cart/:id` - updates listing (as in quantity) in user's shopping cart
* `DELETE /api/cart/:id` - deletes specified listing from shopping cart 



