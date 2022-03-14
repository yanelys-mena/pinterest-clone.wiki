# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| bio             | text      |                       |
| website         | string(100)    |                   |
| hashed_password | string    | not null              |


# Pins

| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| title           | string(100)  | not null              |
| description     | text(500)    |                       |
| image           | string(800)  | not null              |
| link            | string(800)  |                       |
| user_id         | integer      | not null, foreign key |

* `user_id` references `Users` table


# Boards

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | string(50)   | not null, unique      |
| secret      | integer      | not null              |
| url         | string       |                       |
| collaborators | integer    |                       |
| user_id      | integer    |      not null          |



# PinsOnBoards

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| pin_id      | integer      | not null              |
| board_id    | integer      | not null              |


# Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text      |                       |
| rating      | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| created_at  | date      | not null              |
| updated_at  | date      | not null              |
| url         | string    |                       |

* `product_id` references `Products` table
* `user_id` references `Users` table

# Purchases

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| purchase_date| date     | not null              |
| quantity    | integer   | not null              |

* `product_id` references `Products` table
* `user_id` references `Users` table