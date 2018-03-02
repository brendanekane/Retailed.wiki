# Schema


### Users
| column           | data type | details
| ---------------- |:---------:| -------------------------:|
| id               | integer  | not null, primary key     |
| username         | string   | not null, indexed, unique |
| email            | string   | not null, indexed, unique |
| image_url        | string   | not null                  |
| password_digest  | string   | not null                  |
| session_token    | string   | not null                  |
| created_at       | datetime | not null                  |
| updated_at       | datetime | not null                  |


### Products
| column           | data type | details
| ----------------- |:--------:| ------------------------------:|
| id                | integer  | not null, primary key          |
| user_id           | integer  | not null, foreign key, indexed |
| price             | integer  | not null                       |
| designer          | string   | not null                       |
| name              | string   | not null                       |
| clothing_type     | string   | not null                       |
| size              | string   | not null                       |
| clothing_category | string   | not null                       |
| created_at        | datetime | not null                       |
| updated_at        | datetime | not null                       |


### Photos
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| product_id | integer  | not null, foreign key, indexed |
| image_url  | string   | not null                       |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |


### Likes
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| user_id    | integer  | not null, foreign key, indexed |
| product_id | integer  | not null, foreign key, indexed |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |


### User_photos
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| user_id    | integer  | not null, foreign key, indexed |
| photo_id   | integer  | not null, foreign key, indexed |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |