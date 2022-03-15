![Screen Shot 2022-03-15 at 11 05 51 AM](https://user-images.githubusercontent.com/88916829/158408032-8917ce67-a454-4f5c-9009-5f4eee4be214.png)

# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string(35)    | not null, unique      |
| email           | string(255)    | not null, unique      |
| photo             | string(255)      |                       |
| bio             | text      |                       |
| website         | string(255)    |                   |
| hashed_password | string(255)    | not null              |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |


# Pins

| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| title           | string(100)  | not null              |
| description     | text(500)    |                       |
| image           | string(800)  | not null              |
| link            | string(800)  |                       |
| user_id         | integer      | not null, foreign key |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |

* `user_id` references `Users` table


# Boards

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | string(50)   | not null, unique      |
| secret      | integer      | not null              |
| user_id      | integer    |      not null, foreign key         |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |

* `user_id` references `Users` table


# Pins_Boards

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| pin_id      | integer      | not null, foreign key          |
| board_id    | integer      | not null, foreign key      |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |

* `pin_id` references `Pins` table
* `board_id` references `Boards` table

# Follows

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| follower_id | integer   | not null, foreign key |
| followed_id | integer   | not null, foreign key |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |

* `follower_id` references `Users` table
* `followed_id` references `Users` table



# Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| content     | text   | not null |
| pin_id | integer   | not null, foreign key |
| user_id | integer   | not null, foreign key |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |

* `pin_id` references `Users` table
* `user_id` references `Pins` table

