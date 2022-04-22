Relay, a Slack clone, is a feature-rich communication platformed with persistent chat rooms, direct messages, and group chats.

# MVP List #

### 1. Deploying to Heroku (0.5 days) ###

### 2. Main Page, User Creation and Authentication - Create, Read, Update (3 days) ###
* Backend database schema and authentication validations
* Users can create accounts, login, and logout
* Frontend Auth/Protected Routes
  * Users must be logged in to access features (redirect to login)
* Demo Login (with already subscribed workplaces and channels*)
  * (Demo login features will be added per phase)

### 3. Workspaces, Live Chat/Websockets (4 days) ###
* Navigate to chat app and open joined workspaces
* Add new workspaces
* Able to see of list of subscribed members to a workspace
* Users are able to see when other users are online or offline
* Messages are sent in real-time without the need for refreshing or polling
* Keep live chat contained to a single chat room until next phase

### 4.  Channels - (3 days) - CRUD ###
* View the channel browser to see the list of channels available
* Utilize previously mentioned live-chat/websockets
  * Refactor so that we broadcast only to specific channels in specific workspaces
* Channels for workspaces can be public or private
* Users are able to join and leave channels (or request access if private)

### 5. Direct Message - CRUD - (2 days) ###
* Utilize previously mentioned live-chat/websockets
  * Refactor so that we broadcast only to a specific user in a workspace
* Messages stored on the backend
* Users will be able to create, read, edit and delete messages intended for one user

### 6. Multi-person DMs - (1 day) ###
* Utilize previously mentioned live-chat/websockets
* Messages are only broadcast and received by group members
* Members can be added or removed
* Group DMs will show up on the left hand sidebar

### 7. Production README - (0.5 days) ###


## Bonus ##
* Users are able to delete accounts
* Users are able to explore what the company offers (nav links/pages for products, solutions and enterprise)
  * Additional pages that explain how Relay/Slack is useful for enterprises and what features we offer.
  * CSS for each respective page
* Chat Bots
  * Simple chat bots such as a bot to add items to a personalized list
* Search Functionality
  * Search for past messages and filter those searched messages by user, date, channel, etc.
* Notifications
  * Bold channel or message on the sidebar with a red badge indicating the number of unread messages
* Able to see when others are typing
  * If you are in the same chat window as someone typing there should be an indicator that another user is typing
* Emojis/Reactions
  * Add default emojis that you can use to react to messages
  * Persist to database
* Profiles for users
  * Users are able to add additional profile information per workspace including pictures and titles