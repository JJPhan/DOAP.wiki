# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
`users`
* `POST /api/users` - signup

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`sneakers`
* `GET /api/sneakers` - returns relevant sneakers (filtered by `data` / `params`)
* `GET /api/sneakers/:id` - return sneaker by `id`

`listings`
* `GET /api/user/sneakers/:id/listings` - returns all listings for a sneaker
* `POST /api/user/sneakers/:id/listings` - creates a new listing for a sneaker
* `GET  /api/user/sneakers/:id/listings/:listing_id` -  returns a specific listing for a sneaker 
* `PATCH /api/user/sneakers/:id/listings/:listing_id` - updates listing for a specific sneaker
* `DELETE /api/user/sneakers/:id/listings/:listing_id` - deletes listing for a specific sneaker



`shopping_cart`
* `GET /api/user/:id/cart` - return all listings in user's shopping cart
* `POST /api/user/:id/cart` - adds listing to user's shopping cart
* `DELETE /api/user/:id/cart/:listing_id` - deletes specified listing from shopping cart 
