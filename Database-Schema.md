# Schema


### users
| column           | data type | details
| ---------------- |:---------:| -----------------------------:|
| id               | integer  | not null, primary key          |
| email            | string   | not null, indexed, unique      |
| password_digest  | string   | not null                       |
| session_token    | string   | not null                       |
| created_at       | datetime | not null                       |
| updated_at       | datetime | not null                       |
| transactions     | integer  | default: 0                     |
| height           | integer  | default: 0                     |
| weight           | integer  | default: 0                     |
| location         | string   | default: "United States"       |
| avatar_url       | string   | not null                       |



### products
| column           | data type | details
| ----------------- |:--------:| ------------------------------:|
| id                | integer  | not null, primary key          |
| user_id           | integer  | not null, foreign key, indexed |
| price             | float    | not null                       |
| designer          | string   | not null                       |
| name              | string   | not null                       |
| clothing_type     | string   | not null                       |
| size              | string   | not null                       |
| clothing_category | string   | not null                       |
| description       | string   | optional                       |
| created_at        | datetime | not null                       |
| updated_at        | datetime | not null                       |


### product_photos
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| product_id | integer  | not null, foreign key, indexed |
| image_url  | string   | not null                       |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |


### cart_items
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| product_id | integer  | not null, foreign key          |
| user_id    | integer  | not null, foreign key          |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |
