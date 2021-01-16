### 1. Hosting on Heroku (1/19/2021)
### 2. New Account Creation, login, and guest/demo-login (1/20/2021, 2 days)
* Users can create a new account
* Users can log in and out of their account
* Users can log in as a guest with a demo account
* Users have limited functionalities when not logged in
* Users will be prompted with an error message when login or signup fails

### 3. Servers (1/22/2021, 2 days)
* Users can create Servers
* Users can set an image for their server 
* Server images will be stored in AWS server
* All subscribed servers are displayed on every page on the left
  * All channels and subscribed users within a server are displayed
* Hosts of server can add other users to their server
* Users can explore public servers (redirect to https://disboard.org/servers or create public server index page)
* **Bonus1**: Users can group and rearrange servers into subgroups
* **Bonus2**: Users can search past messages within the server

### 4. Channels within servers (1/24/2021, 2 days)
* Hosts of server can create a channels 
* Hosts of server can create channel categories
* Hosts of server can delete/rename the server
* Hosts can pin and unpin messages to channels
* Modals will be used for pins and user profile information
* **Bonus**: Hosts can create Voice Channels 

### 5. Live Chat (1/26/2021, 2 days)
* Each channel and conversation will display a live chat
* Users can send messages to all subscribed users within a channel or conversation
* An option to edit/delete/pin a message will be displayed when message is hovered
  * pinned messages can be accessed through the pin button
  * clicking on a pinned message will jump to the pinned message within the live chat
* WebSocket will be utilized for the live chat
* Users can load previous messages by scrolling
* Messages will have a timestamp for when it is created or updated

* **Bonus**: Users can reply to a message by hovering over a message and clicking reply

### 6. Direct Messaging via private servers (1/28/2021, 2 days)'
* Users can add/delete friends
* Users can start private or group conversations with other users
  * clicking a user in the friend list will open a previous conversation or create a new conversation if it does not exist
  * clicking a user in a subscriber list will open a direct message form, and when the message is submitted, a new conversation will be created if it doesn’t already exist
* Users can pin and unpin messages to conversation

* **Bonus**: users can search previous messages within the conversation
### 7. Production README (01/29/2021)


