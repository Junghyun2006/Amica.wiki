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

