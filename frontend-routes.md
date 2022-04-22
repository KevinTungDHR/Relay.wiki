# Frontend Routes and Components #


* `/`
  * Landing Page with Nav-Links and Sign-In Link (When Signed Out)
  * Link to launch slack (When Signed In)
* `/signin`
  * Sign In Form
* `/signup`
  * Sign up Form

* `/client` - Main chat app page for communication
  * `Client Component`
  * `WorkspaceIndexComponent`
     * Sidebar with links to each workspace
  * `MessageableIndexComponent`
     * Sidebar adjacent to WorkspaceIndexComponent that lists all the subscribed channels and direct messages
  * `/client/:workspaceId/:messagesId`
     * `Chat Component`
     * Each messagesId will correspond to either a channel, group chat or direct chat
  * `/client/:workspaceId/:messagesId/thread/:threadId`
     * `ThreadComponent` that appears on the right side of the screen
     * Threads are always linked to a parent comment and will have a nested id
  * `/client/:workspaceId/user_profile/:user_id`
     * `UserProfileComponent` that appears on the right side of the screen
     * Profiles are per workspace

### NavBar Paths ###
* `/features`
  * Highlighting Product Features
* `/features/channels`
  * Channels description
* `/trust/security`
  * Description of security features
* `/enterprise`
  * Examples of enterprise uses (Fox, Uber, Target, etc.)
* `/pricing`
  * Pricing Packages

