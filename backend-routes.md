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
* `GET /api/subscriptions` - get all subscriptions for a user (Should this include ones for not open workspaces?)
(? Do I need to CRUD subscriptions routes that are separate from their respective types?)

### workspace ###

* `GET /api/workspaces` - get workspaces related to a user (Not the ones currently open)
* `POST /api/workspaces` - create a workspace
* `PATCH /api/workspaces` - update a workspace
* `DELETE /api/workspaces` - delete a workspace (as an owner)

### channels ###
* `GET /api/channels` - get all channels for a workplaces
* `POST /api/channels` - create a new channel
* `PATCH /api/channels` - update a channel
* `DELETE /api/channels` - delete a channel (as the admin)

### direct chat ###
* `GET /api/direct-chats` - get all conversations for a user in a workplace
* `POST /api/direct-chats` - start a new direct conversation
* `DELETE /api/direct-chats` - close a conversation

### group chat ###
* `GET /api/group-chats` - get all group chats for a user in a workplace
* `POST /api/group-chats` - start a new group chat
* `PATCH /api/group-chats` - update (add/remove) members to group chat (Need to figure out separation of permissions to remove members or if that's even a thing)
* `DELETE /api/group-chats` - close a conversation

### threads ###
* `GET /api/threads` - get all threads for a user in a workplace
* `POST /api/threads` - start a new thread

### messages ###
* `GET /api/messages` - gets all messages (filtered by either user or params)
* `GET /api/messages/:id` - get specific message
* `POST /api/messages` - creates a message
* `PATCH /api/messages/:id` - edit a message
