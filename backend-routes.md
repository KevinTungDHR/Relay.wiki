## HTML ##

* `GET /` `StaticPages#root`

## API Endpoints ##

### users ###

* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update an existing user
* `DELETE /api/users/:id` - delete an existing user

### session ###

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### subscriptions ###

* `POST /api/subscriptions` - subscribe to subscription (workspace, channel, group chat)
* `DELETE /api/subscriptions/:id` - unsubscribe from a subscription

### workspace ###
* `GET /api/workspaces` - 
  * GET all subscribed workplaces for a user. 
  * Should use current_user to see which user we are checking.
  * Should be able to take params for whether or not the user wants only workplaces they are currently signed into.
* `GET /api/workspaces/:id` - Probably the most important route. Get all workspace and associated message data for a specific workplace. This is where all the redux state data will come from on the initial connection/load.
* `POST /api/workspaces/:id` - create a workspace
* `PATCH /api/workspaces/:id` - update a workspace
* `DELETE /api/workspaces/:id` - delete a workspace (as an owner)

### channels ###
* `GET /api/channels/:id` - get channel information when a user first subscribes
* `POST /api/channels` - create a new channel
* `PATCH /api/channels` - update a channel
* `DELETE /api/channels` - delete a channel (as the admin)

### direct chat ###
* `GET /api/direct-chats/:id` - get messages for a specific direct chat when they first subscribe
* `POST /api/direct-chats` - start a new direct conversation
* `DELETE /api/direct-chats` - close a conversation

### group chat ###
* `POST /api/group-chats` - start a new group chat
* `PATCH /api/group-chats` - update (add/remove) members to group chat (Need to figure out separation of permissions to remove members or if that's even a thing)
* `DELETE /api/group-chats` - close a conversation

### threads ###
* `POST /api/threads` - start a new thread

### messages ###
* `POST /api/messages` - creates a message
* `PATCH /api/messages/:id` - edit a message
