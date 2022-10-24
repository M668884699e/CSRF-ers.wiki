## Users
* **GET** - /authenticate
    * Verify user authentication
* **GET** - /unauthorized
    * Respond user as unauthorized
* **GET** - /users
    * Get all users
* **GET** - /users/current
    * Get user by id
* **GET** - /users/logout
    * Log out of the current user
* **POST** - /users/login
    * Log into the existing user
* **POST** - /users/signup
    * Create a new user 
* **PUT** - /users
    * Update user information (username, first/last name, email, etc.)
* **DELETE** - /users
    * Delete user

## Messages
* **GET** - /messages
    * Get all available messages
* **POST** - /messages
    * Create new message
* **PUT** - /messages/:messageId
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
* **PUT** - /channels/:channelId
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
* **PUT** - /dmr/:dmrId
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

__PUT__ /notifications/:notificationId

Update: remove the notification symbol once read as seen, change notification sound, and change notification settings.