## Postgresql Database Schema ##

### Users ###

| column name     | data type | details                |
|-----------------|-----------|------------------------|
| id              | integer   | not null, primary key  |
| email           | string    | not null, unique index |
| display_name    | string    | not null, index        |
| password_digest | string    | not null               |
| session_token   | string    | not null, unique index |
| created_at      | datetime  | not null               |
| updated_at      | datetime  | not null               |

* index on `email`, `display_name`, `session_token`
* `email` and `session_token` => unique: true

### Associations ###
* `has_many` `subscriptions`
* `has_many` `workspaces`, `channels`, `direct chats`, `group chats`, `threads` `through` `subscriptions`
* `has_many` `messages`
* `has_many` `owned workspaces`
* `has_many` `admined channels`

### Subscriptions ###

| column name        | data type | details                 |
|--------------------|-----------|-------------------------|
| id                 | integer   | not null, primary key   |
| user_id            | integer   | not null, foreign key   |
| subscribeable_id   | big int   | not null, foreign key   |
| subscribeable_type | string    | not null                |
| pending            | boolean   | not null, default: true |
| signed_in          | boolean   | not null, default: true |
| created_at         | datetime  | not null                |
| updated_at         | datetime  | not null                |


* Subscribeable_type: `Workspaces`, `Channels`, `Group Chats`, `Threads`, (`Direct Messages`?)
* validates :user_id, uniqueness: { scope: [:subscription_id, :subscription_type] }
* Added a signed_in boolean because you can be subscribed to a workplace but not signed in if you don't want it to show up in your slack

### Associations ###
* `belongs to` `subscribeable`, `polymorphic: true`
* `belongs_to` for user created from validation

### Workspaces ###

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| url         | string    | not null              |
| owner_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

### Associations ###
* `belongs_to` `owner`
* `has_many` `subscriptions`
* `has_many` `members` `through` `subscriptions`
* `has_many` `channels`
* `has_many` `direct chats`
* `has_many` `group chats`
* `has_many` `threads`

### Channels ###

| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
| name         | string    | not null, indexed       |
| description  | string    |                         |
| admin_id     | integer   | not null, foreign key   |
| workspace_id | integer   | not null, foreign key   |
| public       | boolean   | not null, default: true |
| created_at   | datetime  | not null                |
| updated_at   | datetime  | not null                |

### Associations ###
* `belongs_to` `admin`
* `belongs_to` `workspace`
* `has_many` `subscriptions`
* `has_many` `members` `through` `subscriptions`
* `has_many` `messages`

### Direct Chat ###

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| workspace_id | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

### Associations ###
* `belongs_to` `workspace`
* `has_many` `subscriptions`
* `has_many` `users` `through` `subscriptions`
* `has_many` `messages`

* need validation to ensure maximum number of subscribers is 2
* `validates_length_of :users maximum: 2`

### Group Chat ###

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| workspace_id | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

### Associations ###
* `belongs_to` `workspace`
* `has_many` `subscriptions`
* `has_many` `users` `through` `subscriptions`
* `has_many` `messages`

* validate_length_of :users maximum: 9

### Threads ###

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| parent_message_id | integer   | not null, foreign key |
| workspace_id      | integer   | not null, foreign key |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |

### Associations ###
* `belongs_to` `workspace`
* `belongs_to` `parent_message`
* `has_many` `subscriptions`
* `has_many` `users` `through` `subscriptions`
* `has_many` `messages`

### Messages ###

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | text      | not null              |
| author_id        | integer   | not null, foreign key |
| messageable_type | string    | not null              |
| messageable_id   | big int   | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |


### Associations ###
* `belongs_to` :messageable, polymorphic: true
* `belongs_to` `author`

Polymorphic associations:
* messageable_types: `Channels`, `Direct Chat`, `Group Chat` and `Threads`

### Bonus ###

* Roles
* User Profile - (To set status, profile picture, title, location, etc.)
* @mentions
* Reactions
* Pinning
* Guest Users

