### 1. Hosting on Heroku (1/19/2021)
### 2. New Account Creation, login, and guest/demo-login (1/20/2021, 2 days)
* Users can create a new account
* Users can log in and out of their account
* Users can log in as a guest with a demo account
* Users have limited functionalities when not logged in
* Users will be prompted with an error message when login or signup fails
* **Bonus**: Multiple users can have the same username, but unique tags.

### 3. Servers (1/22/2021, 2 days)
* Users can create/delete servers
* Users can set an image for their server 
* Server images will be stored in AWS server
* All subscribed servers are displayed on the left of every page
  * All channels and subscribed users are displayed within a server
* Hosts can add/remove other users
* Users can explore public servers (redirect to https://disboard.org/servers or create public server index page)
* **Bonus 1**: Users can group and rearrange servers into subgroups
* **Bonus 2**: Users can search past messages within the server

### 4. Channels within servers (1/24/2021, 2 days)
* Hosts can create channels 
  * channel type can be either text or voice
* Hosts can create collapsible channel categories
* Hosts can delete/rename channels
* **Bonus**: Hosts can pin messages to the channel

### 5. Live Chat (1/26/2021, 2 days)
* WebSocket will be utilized for the live chat
* Each channel and conversation will display a live chat
* Users can send messages to all subscribed users within a channel or conversation
* An option to edit/delete a message will be displayed when message is hovered
* Users can load previous messages by scrolling
* Messages will have a timestamp for when it is created or updated
* **Bonus**: Users can reply to a message/pin by hovering over a message and clicking reply/pin
  * pinned messages can be accessed through the pin button
  * clicking on a pinned message will jump to the pinned message within the live chat

### 6. Direct Messaging via private servers (1/28/2021, 2 days)'
* Users can add/delete friends
* Users can start private or group conversations with other users
  * clicking a user in the friend list will open a previous conversation or create a new conversation if it doesn’t already exist
  * clicking a user in a subscriber list will display a pop-up with profile information/direct message form        
  * when the direct message is sent, a new conversation will be created if it doesn’t already exist
* **Bonus 1**: Users can pin and unpin messages to the conversation
* **Bonus 2**: Users can search previous messages within the conversation
### 7. Production README (01/29/2021)


