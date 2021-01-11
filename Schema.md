### users
| Column Name     | Data Type | Details                   | Description                       |
|-----------------|-----------|---------------------------|-----------------------------------|
| id              | integer   | not null, primary key     | User's unique id                  |
| email           | string    | not null, unique, indexed | User's email                      |
| username        | string    | not null, unique, indexed | User's username                   |
| date_of_birth   | datetime  | not null                  | User's Date of Birth              |
| password_digest | string    | not null                  | User's encrypted password         |
| session_token   | string    | not null, unique, indexed | User's unique session token       |
| created_at      | datetime  | not null                  | Automatically generated timestamp |
| updated_at      | datetime  | not null                  | Automatically generated timestamp |

* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`
* avatars - ActiveStorage

### servers
| Column name | Data Type | Details                        | Description                       |
|-------------|-----------|--------------------------------|-----------------------------------|
| id          | integer   | not null, primary key          | Server's unique id                |
| name        | string    | not null, unique, indexed      | Server's name                     |
| host_id     | string    | not null, indexed, foreign key | Server host's id                  |
| created_at  | datetime  | not null                       | Automatically generated timestamp |
| updated_at  | datetime  | not null                       | Automatically generated timestamp |

* index on `name, unique: true`
* index on `host_id`
* `host_id` references `user_id`
* server image - ActiveStorage
