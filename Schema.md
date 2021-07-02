### `users`
| Column Name | Data Type | Details |
|-------------------------|------------|-------------------|
| `id` | integer | not null, primary key |
| `username` | string | not null |
| `email` | string | not null |
| `password digest` | string | not null |
| `session_token` | string | not null, indexed unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on: `email, unique: true`
* index on: `username, unique: true`
* index on: `session_token, unique: true`


### `products`
| Column Name | Data Type | Details |
|-------------------------|------------|-------------------|
| `id` | integer | not null, primary key |
| `product_name` | string | not null |
| `product_description`  | string | not null |
| `seller_id` | integer| not null |
| `category_id` | integer | not null |
| `price`| integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on: `seller_id, unique: true`

### `shopping_carts`
| Column Name | Data Type | Details |
|-------------------------|------------|-------------------|
| `id` | integer | not null, primary key |
| `product_id` | integer | not null |
| `user_id`  | integer | not null |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


### `reviews`
| Column Name | Data Type | Details |
|-------------------------|------------|-------------------|
| `id` | integer | not null, primary key |
| `product_id` | integer | not null |
| `rating`  | integer | not null |
| `comment` | string | not null |
| `user_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `categories`
| Column Name | Data Type | Details |
|-------------------------|------------|-------------------|
| `id` | integer | not null, primary key |
| `product_id` | integer | not null |
| `category name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |




