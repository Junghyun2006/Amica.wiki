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
* avatar - `AWS`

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
* `has many :subscriptions, as: :sub_poly`
* server image - `AWS`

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
* `has many :subscriptions, as: :sub_poly`
* `has many :messages, as: :message_poly`
* `has many :pins, as: :pin_poly`

### friends
| Column Name | Data Type | Details                        | Description                       |
|-------------|-----------|--------------------------------|-----------------------------------|
| id          | integer   | not null, primary key          | id of friendship between users    |
| user_id     | integer   | not null, indexed, foreign key | id of User                        |
| friend_id   | integer   | not null, indexed, foreign key | id of Friend                      |
| created_at  | datetime  | not null                       | Automatically generated timestamp |
| updated_at  | datetime  | not null                       | Automatically generated timestamp |

* `user_id, friend_id` references `users`
* index on `user_id, friend_id`

### conversations
| Column Name | Data Type | Details               | Description                       |
|-------------|-----------|-----------------------|-----------------------------------|
| id          | integer   | not null, primary key | id of conversation                |
| name        | string    | not null              | names of direct or group message  |
| created_at  | datetime  | not null              | Automatically generated timestamp |
| updated_at  | datetime  | not null              | Automatically generated timestamp |

* `name` naming convention:
  * Direct messages - receivers username
  * Group messages - usernames of users separated by comma (sorted alphabetically)
* `has many :subscriptions, as: :sub_poly`
* `has many :messages, as: :message_poly`
* `has many :pins, as: :pin_poly`


### subscriptions
| Column Name | Data Type  | Details                        | Description                                                          |
|-------------|------------|--------------------------------|----------------------------------------------------------------------|
| id          | integer    | not null, primary key          | id of subscription, can reference servers or conversations           |
| user_id     | integer    | not null, indexed, foreign key | id of user                                                           |
| sub_poly    | references | polymorphic                    | servers and conversations will reference this table by sub_poly_type |
| created_at  | datetime   | not null                       | Automatically generated timestamp                                    |
| updated_at  | datetime   | not null                       | Automatically generated timestamp                                    |

* `server_id` references `servers`
* `user_id` references `users`
* index on `server_id, user_id`
* `belongs_to :sub_poly, polymorphic: true`
  * automatically generates `sub_poly_type, sub_poly_id`
  * automatically generates index on `[sub_poly_type, sub_poly_id], unique: true`

### messages
| Column name  | Data Type | Details                        | Description                             |
|--------------|-----------|--------------------------------|-----------------------------------------|
| id           | integer   | not null, primary key          | id of message                           |
| sender_id    | integer   | not null, indexed, foreign key | id of the sender                        |
| message_body | text      | not null                       | body of message                         |
| message_poly | references| polymorphic                    | may ref channels or conversations       |
| created_at   | datetime  | not null                       | Automatically generated timestamp       |
| updated_at   | datetime  | not null                       | Automatically generated timestamp       |

* `sender_id` references `users`
* index on `sender_id`
* `belongs_to :message_poly, polymorphic: true`
  * automatically generates `message_poly_type, message_poly_id`
  * automatically generates index on `[message_poly_type, message_poly_id], unique: true`

### pins
| Column name  | Data Type | Details                        | Description                             |
|--------------|-----------|--------------------------------|-----------------------------------------|
| id           | integer   | not null, primary key          | id of pin                               |
| message_id   | integer   | not null, indexed, foreign key | id of the message that has been pinned  |
| pin_poly     | references| polymorphic                    | may ref channels or conversations       |
| created_at   | datetime  | not null                       | Automatically generated timestamp       |
| updated_at   | datetime  | not null                       | Automatically generated timestamp       |

* `message_id` references messages
* index on `message_id`
* `belongs_to :pin_poly, polymorphic: true`
  * automatically generates `pin_poly_type, pin_poly_id`
  * automatically generates index on `[pin_poly_type, pin_poly_id], unique: true`
