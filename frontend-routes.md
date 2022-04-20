# Frontend Routes and Components #


* `/`
  * Landing Page with Nav-Links and Sign-In Link (When Signed Out)
  * Link to launch slack (When Signed In)

* `/signin`
  * Sign In page
* `/signup`
  * Sign up page
* `/client`
  * Main chat app page for communication
* `/client/:workspaceId/:messagesId
  * Each messagesId will correspond to either a channel, group chat or direct chat
* `/client/:workspaceId/:messagesId/thread/:threadId
  * Threads are always linked to a parent comment and will have a nested id

* `/features`
  * Highlighting Product Features
* `/features/channels`
  * Channels description

