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
* avatar - ActiveStorage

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

### channels
| Column name | Data Type | Details                         | Description                                           |
|-------------|-----------|---------------------------------|-------------------------------------------------------|
| id          | integer   | not null, primary key           | Channel's unique id                                   |
| name        | string    | not null                        | Channel's name                                        |
| server_id   | integer   | not null, indexed, foreign key  | Channel's server id                                   |
| voice       | boolean   | not null, default false         | Channels have an option between text or voice channel |
| created_at  | datetime  | not null                        | Automatically generated timestamp                     |
| updated_at  | datetime  | not null                        | Automatically generated timestamp                     |

* index on `server_id`
* `server_id` references `server`

