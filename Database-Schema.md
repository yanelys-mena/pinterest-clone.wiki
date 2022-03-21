![](https://user-images.githubusercontent.com/88916829/159371440-65364c69-76ec-4261-8e8a-38dd97fd8742.png)
# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string(30)    | not null, unique      |
| email           | string(255)    | not null, unique      |
| photo (url)         | string(255)      |                       |
| bio             | text      |                       |
| website         | string(500)    |                   |
| hashed_password | string(255)    | not null              |
| created_at | datetime    | not null              |
| updated_at | datetime    | not null              |


# Pins

| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | not null, primary key |
| title           | string(100)  | not null              |
| description     | text(500)    |                       |
| image           | string(255)  | not null              |
| link            | string(255)  |                       |
| user_id         | integer      | not null, foreign key |

* `user_id` references `Users` table


# Boards

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | string(50)   | not null      |
| user_id      | integer    |      not null, foreign key         |

* `user_id` references `Users` table


# Pins_Boards Table

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| pin_id      | integer      | not null, foreign key          |
| board_id    | integer      | not null, foreign key      |

* `pin_id` references `Pins` table
* `board_id` references `Boards` table

# Follows

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| follower_id | integer   | not null, foreign key |
| followed_id | integer   | not null, foreign key |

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

