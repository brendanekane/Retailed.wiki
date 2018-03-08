# Schema


### Users
| column           | data type | details
| ---------------- |:---------:| -----------------------------:|
| id               | integer  | not null, primary key          |
| username         | string   | not null, indexed, unique      |
| email            | string   | not null, indexed, unique      |
| passwordDigest   | string   | not null                       |
| sessionToken     | string   | not null                       |
| imageUrl         | string   | not null                       |
| createdAt        | datetime | not null                       |
| updatedAt        | datetime | not null                       |


### Products
| column           | data type | details
| ----------------- |:--------:| ------------------------------:|
| id                | integer  | not null, primary key          |
| userId            | integer  | not null, foreign key, indexed |
| price             | float    | not null                       |
| designer          | string   | not null                       |
| name              | string   | not null                       |
| clothingType      | string   | not null                       |
| size              | string   | not null                       |
| clothingCategory  | string   | not null                       |
| likes             | integer  | not null                       |
| createdAt         | datetime | not null                       |
| updatedAt         | datetime | not null                       |


### Photos
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| productId  | integer  | optional, foreign key, indexed |
| imageUrl   | string   | not null                       |
| createdAt  | datetime | not null                       |
| updatedAt  | datetime | not null                       |


### Likes
| column           | data type | details
| ---------- |:--------:| ------------------------------:|
| id         | integer  | not null, primary key          |
| userId     | integer  | not null, foreign key, indexed |
| productId  | integer  | not null, foreign key, indexed |
| createdAt  | datetime | not null                       |
| updatedAt  | datetime | not null                       |
