### Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | bigint    | not null, primary key |
| fname           | string    | not null              |
| lname           | string    | not null              |
| username        | string    | not null              |
| email           | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

+ index on username, unique: true
+ index on email, unique: true
+ index on session_token, unique: true


### Groups (classes)

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | bigint    | not null, primary key |
| name            | string    | not null              |
| day_of_week     | string    | not null              |
| instructor_name | string    | not null              |
| time            | string    |                       |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |


### Reservations

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| user_id     | bigint    | not null              |
| group_id    | bigint    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


### Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| user_id     | bigint    | not null              |
| group_id    | bigint    | not null              |
| summary     | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

