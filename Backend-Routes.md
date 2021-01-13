### `users`
- `GET /api/users` - returns the searched user information
- `GET /api/users/:id` - returns the user's profile
- `POST /api/users` - signs up user

### `session`
- `POST /api/session` - sign-in user
- `DELETE /api/session` - sign-out user

### `servers`
- `GET /api/servers` - returns the searched server information
- `POST /api/servers` - create a new server
- `PATCH /api/servers/:id` - edit server information
- `DELETE /api/servers/:id` - deletes server

### `channels`
- `Get /api/channels` - returns a list of channels
- `POST /api/channels` - create a new channel
- `PATCH /api/channels/:id` - edit channel information
- `DELETE /api/channels/:id` - delete channel

### `channel_messages`
- `GET /api/channel_messages` - returns a list of channel messages
- `POST /api/channel_messages` - create a new channel_message
- `PATCH /api/channel_messages/:id` - edit channel_message 
- `DELETE /api/channel_messages/:id` - delete channel_message

### `direct_messages`
- `GET /api/direct_messages` - return a list of direct messages
- `POST /api/direct_messages` - create a new direct_message
- `PATCH /api/direct_messages/:id` - edit direct_message 
- `DELETE /api/direct_messages/:id` - delete direct_message

### `friends`
- `POST /api/friends` - add friend
- `DELETE /api/friends/:id` - delete friend


### `subscriptions`
- `POST /api/subscriptions` - subscribe to a server
- `DELETE /api/subscriptions/:id` - unsubscribe to a server

*How do I set up backend routing for relational data?

1     Return all channels for a specific server
1.    Return all subscriptions for a specific server
1.    Return all channel messages for a specific channel
1.    Return all direct messages for a specific conversation between two users
