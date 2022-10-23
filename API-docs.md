## Users
* **GET** - /users
    * Get all users
* **GET** - /users/:userId
    * Get user by id
* **GET** - /users/:userId/messages
    * Get all user messages
* **GET** - /user/:userId/dmr
    * Get all DirectMessageRooms user is a part of
* **GET** - /user/:userId/channels
    * Get all Channels user is a part of
* **POST** - /users
    * Create new user
* **PUT/PATCH** - /users/:userId
    * Update user information (username, first/last name, email, etc.)
* **DELETE** - /users/:userId
    * Delete user


## Messages
* **POST** - /messages
    * Create new message
* **PUT/PATCH** - /messages/:messageId
    * Update sent message
* **DELETE** - /messages/:messageId
    * Delete message


## Channels
* **GET** - /channels
    * Get all channels
* **GET** - /channels/:channelId
    * Get channel by id
* **GET** - /channels/:channelId/users
    * Get all channel users
* **GET** - /channels/:channelId/messages
    * Get all channel messages
* **POST** - /channels
    * Create a new channel
* **POST** - /channels/:channelId/users/:userId
    * Add a new user to the channel
* **PUT/PATCH** - /channels/:channelId
    * Update channel settings
* **DELETE** - /channels/:channelId
    * Delete channel


## DirectMessageRooms
* **GET** - /dmr
    * Get all DirectMessageRooms
* **GET** - /dmr/:dmrId
    * Get DirectMessageRoom by id
* **GET** - /dmr/:dmrId/users
    * Get all users in DirectMessageRooms
* **GET** - /dmr/:dmrId/messages
    * Get all messages in a DirectMessageRoom
* **POST** - /dmr
    * Create new DirectMessageRoom
* **PUT/PATCH** - /dmr/:dmrId
    * Update DirectMessageRoom settings
* **DELETE** - /dmr/:dmrId
    * Delete DirectMessageRoom



## Live Chat(Bonus)
* **GET** - /chats/:chatId
    * Read all messages in a live chat
* **POST** - /chats
    * Create a live chat session
* **POST** - /chats/:chatId
    * Create a live chat message
* **DELETE** - chats/:chatId
    * Delete a Live chat session



## Search Messages(Bonus)

__GET__ - /search/?keyword

Read all messages of a search

## Notifications (Bonus)

__GET__ /notifications/:notificationId

Read the symbol notification

__PUT/PATCH__ /notifications/:notificationId

Update: remove the notification symbol once read as seen, change notification sound, and change notification settings.