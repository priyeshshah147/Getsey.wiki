# HTML
* `GET/` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET/api/users/:id` User profile page
* `POST/api/users` registers a new user

### `session`
* `POST/api/session` User sign-in
* `DELETE/api/session` User sign-out

### `products`
* `GET/api/products` Displays all the products
* `GET/api/products/{search input}` Displays all product relevant to search name
* `GET/api/products/:id` Product's show page
* `GET/api/category/:id/products` Displays products of a category 

### `reviews`
* `POST/api/products/:product_id/reviews` Displays all reviews of a product
* `PATCH/api/reviews/:id` Edit of a review
* `DELETE/api/products/:product_id/reviews/:id` Deletes review of a product


### `cart`
* `GET/api/cart` Displays all items in the cart
* `PATCH/api/cart/:id` Edit page for the cart
* `DELETE/api/cart/:id` Removing item existing in cart
