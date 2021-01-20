### `users`
- `GET /api/users/:id` - returns the user's information
- `POST /api/users` - sign up 

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `servers`
- `GET /api/servers/:id` - returns server
- `POST /api/servers` - create a new server
- `PATCH /api/servers/:id` - edit server information
- `DELETE /api/servers/:id` - deletes server

### `channels`
- `GET /api/servers/:id/channels` - returns all channels that belong to a server
- `GET /api/channels/:id` - returns channel
- `POST /api/channels` - creates a channel
- `PATCH /api/channels/:id` - edit channel information
- `DELETE /api/channels/:id` - delete channel

### `conversation`
- `GET /api/conversation/:id` - returns conversation
- `POST /api/converstaion` - creates a new conversation
- `DELETE /api/conversation/:id` - deletes conversation

### `messages`
- `GET /api/conversations/:conversation_id/messages` - returns all messages that belong to a conversation
- `GET /api/channels/:channel_id/messages` - returns all messages that belong to a channel
- `GET /api/messages` - returns messages for search
- `GET /api/messages/:id` - returns messsage
- `POST /api/messages` - creates a message
- `PATCH /api/messages/:id` - edit message 
- `DELETE /api/messages/:id` - delete message

### `friends`
- `GET /api/friends/:id` - returns friends
- `POST /api/friends` - add friend
- `DELETE /api/friends/:id` - delete friend


### `subscriptions`
- `GET /api/conversations/:conversation_id/subscriptions` - returns all subscriptions that belong to a conversation
- `GET /api/servers/:server_id/subscriptions` - returns all subscriptions that belong to a server
- `GET /api/subscriptions/:id` - returns subscriptions
- `POST /api/subscriptions` - create subscription
- `DELETE /api/subscriptions/:id` - delete subscription

### `pins`
- `GET /api/conversations/:conversation_id/pins` - returns all pins that belong to a conversation
- `GET /api/channels/:channel_id/pins` - returns all pins that belong to a channel
- `GET /api/pins/:id` - returns pin
- `POST /api/pins` - create pin
- `DELETE /api/pins/:id` - delete pin

