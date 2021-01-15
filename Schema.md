### users
| Column Name     | Data Type | Details                   | Description                       |
|-----------------|-----------|---------------------------|-----------------------------------|
| id              | integer   | not null, primary key     | User's unique id                  |
| email           | string    | not null, unique, indexed | User's email                      |
| username        | string    | not null, unique, indexed | User's username                   |
| tag             | integer   | not null                  | User's unique tag                 |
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

### friends
| Column name | Data Type | Details                        | Description                       |
|-------------|-----------|--------------------------------|-----------------------------------|
| id          | integer   | not null, primary key          | id of friendship between users    |
| user_id     | integer   | not null, indexed, foreign key | id of User                        |
| friend_id   | integer   | not null, indexed, foreign key | id of Friend                      |
| created_at  | datetime  | not null                       | Automatically generated timestamp |
| updated_at  | datetime  | not null                       | Automatically generated timestamp |

* `user_id, friend_id` references `users`
* index on `user_id, friend_id`

### subscriptions
| Column name | Data Type  | Details                        | Description                                                          |
|-------------|------------|--------------------------------|----------------------------------------------------------------------|
| id          | integer    | not null, primary key          | id of subscription, can reference servers or conversations           |
| user_id     | integer    | not null, indexed, foreign key | id of user                                                           |
| subable     | references | polymorphic                    | servers and conversations will reference this table by subable_type  |
| created_at  | datetime   | not null                       | Automatically generated timestamp                                    |
| updated_at  | datetime   | not null                       | Automatically generated timestamp                                    |

* `server_id` references `servers`
* `user_id` references `users`
* index on `server_id, user_id`
* index on  `[subable_type, subable_id], unique: true`

### channel_messages
| Column name  | Data Type | Details                        | Description                             |
|--------------|-----------|--------------------------------|-----------------------------------------|
| id           | integer   | not null, primary key          | id of message                           |
| creator_id   | integer   | not null, indexed, foreign key | id of creator of the message            |
| channel_id   | integer   | not null, indexed, foreign key | id of channel where the message is sent |
| message_body | text      | not null                       | body of message                         |
| created_at   | datetime  | not null                       | Automatically generated timestamp       |
| updated_at   | datetime  | not null                       | Automatically generated timestamp       |

* `creator_id` references `users`
* `channel_id` references `channels`
* index on `creator_id, channel_id`

### direct_messages
| Column name  | Data Type | Details                        | Description                         |
|--------------|-----------|--------------------------------|-------------------------------------|
| id           | integer   | not null, primary key          | id of message                       |
| creator_id   | integer   | not null, indexed, foreign key | id of creator of the message        |
| receiver_id  | integer   | not null, indexed, foreign key | id of user who receives the message |
| message_body | text      | not null                       | body of message                     |
| created_at   | datetime  | not null                       | Automatically generated timestamp   |
| updated_at   | datetime  | not null                       | Automatically generated timestamp   |


* `creator_id, receiver_id` references `users`
* index on `creator_id, receiver_id`