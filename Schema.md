### users
| Column Name     | Data Type | Details                   | Description                       |
|-----------------|-----------|---------------------------|-----------------------------------|
| id              | integer   | not null, primary key     | User's unique id                  |
| email           | string    | not null, unique, indexed | User's email                      |
| username        | string    | not null, unique, indexed | User's username                   |
| tag             | integer   | not null                  | User's unique tag                 |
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
* `host_id` references `users`
* `has many :subscriptions, as: :subscribeable`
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
* `has many :subscriptions, as: :subscribeable`
* `has many :messages, as: :messageable`
* `has many :pins, as: :pinnable`

### friends
| Column Name | Data Type | Details                        | Description                       |
|-------------|-----------|--------------------------------|-----------------------------------|
| id          | integer   | not null, primary key          | id of friendship between users    |
| friend_id   | integer   | not null, indexed, foreign key | id of Friend                      |
| created_at  | datetime  | not null                       | Automatically generated timestamp |
| updated_at  | datetime  | not null                       | Automatically generated timestamp |

* `friend_id` references `users`
* index on `friend_id`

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
* `has many :subscriptions, as: :subscribeable`
* `has many :messages, as: :messageable`
* `has many :pins, as: :pinnable`


### subscriptions
| Column Name     | Data Type  | Details                        | Description                                                          |
|-----------------|------------|--------------------------------|----------------------------------------------------------------------|
| id              | integer    | not null, primary key          | id of subscription, can reference servers or conversations           |
| user_id         | integer    | not null, indexed, foreign key | id of user                                                           |
| subscribeable   | references | polymorphic                    | may ref servers and conversations                                    |
| created_at      | datetime   | not null                       | Automatically generated timestamp                                    |
| updated_at      | datetime   | not null                       | Automatically generated timestamp                                    |

* `server_id` references `servers`
* `user_id` references `users`
* `subscribeable` references `servers` or `conversations`
* index on `server_id, user_id`
* `belongs_to :subscribeable, polymorphic: true`
  * automatically generates `subscribeable_type, subscribeable_id`
  * automatically generates index on `[subscribeable_type, subscribeable_id], unique: true`

### messages
| Column name  | Data Type | Details                        | Description                             |
|--------------|-----------|--------------------------------|-----------------------------------------|
| id           | integer   | not null, primary key          | id of message                           |
| sender_id    | integer   | not null, indexed, foreign key | id of the sender                        |
| message_body | text      | not null                       | body of message                         |
| messageable  | references| polymorphic                    | may ref channels or conversations       |
| created_at   | datetime  | not null                       | Automatically generated timestamp       |
| updated_at   | datetime  | not null                       | Automatically generated timestamp       |

* `sender_id` references `users`
* `messageable` references `channels` or `conversations`
* index on `sender_id`
* `belongs_to :messageable, polymorphic: true`
  * automatically generates `messageable_type, messageable_id`
  * automatically generates index on `[messageable_type, messageable_id], unique: true`

### pins
| Column name  | Data Type | Details                        | Description                             |
|--------------|-----------|--------------------------------|-----------------------------------------|
| id           | integer   | not null, primary key          | id of pin                               |
| message_id   | integer   | not null, indexed, foreign key | id of the message that has been pinned  |
| pinnable     | references| polymorphic                    | may ref channels or conversations       |
| created_at   | datetime  | not null                       | Automatically generated timestamp       |
| updated_at   | datetime  | not null                       | Automatically generated timestamp       |

* `message_id` references messages
* `pinnable` references `channels` or `conversations`
* index on `message_id`
* `belongs_to :pinnable, polymorphic: true`
  * automatically generates `pinnable_type, pinnable_id`
  * automatically generates index on `[pinnable_type, pinnable_id], unique: true`
