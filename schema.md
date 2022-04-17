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
* `has_many` subscriptions
* `has_many` messages
* `has_many` owned workspaces
* `has_many` admined channels

### Subscriptions ###

| column name        | data type | details                 |
|--------------------|-----------|-------------------------|
| id                 | integer   | not null, primary key   |
| user_id            | integer   | not null, foreign key   |
| subscribeable_id   | big int   | not null, foreign key   |
| subscribeable_type | string    | not null                |
| pending            | boolean   | not null, default: true |
| created_at         | datetime  | not null                |
| updated_at         | datetime  | not null                |

* `belongs to` subscribeable, polymorphic: true
* Subscribeable_type: `Workspaces`, `Channels`, `Group Chats`, `Threads`, (`Direct Messages`?)
* validates :user_id, uniqueness: { scope: [:subscription_id, :subscription_type] }

### Workspaces ###

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| url         | string    | not null              |
| owner       | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* belongs to `owner`
* `has_many` members

### Channels ###

| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
| name         | string    | not null                |
| description  | string    |                         |
| admin        | integer   | not null, foreign key   |
| workspace_id | integer   | not null, foreign key   |
| public       | boolean   | not null, default: true |
| created_at   | datetime  | not null                |
| updated_at   | datetime  | not null                |

* belongs to `admin`
* `has_many` members

### Direct Chat ###

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_one_id  | integer   | not null, foreign key |
| user_two_id  | integer   | not null, foreign key |
| workspace_id | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

// Repeated data with users. may need to change

* add_index :direct_chats, [:user_one_id, :user_two_id], unique: true
* `has_many` messages
* `has_many` users

### Group Chat ###

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| workspace_id | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `has_many` messages
* `has_many` members

### Threads ###

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| parent_message | integer   | not null, foreign key |
| workspace_id   | integer   | not null, foreign key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

* `has_many` messages
* `has_many` members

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

* `belongs_to` :messageable, polymorphic: true
* `belongs_to` author

Polymorphic associations:
* messageable_types: `Channels`, `Direct Chat`, `Group Chat` and `Threads`

### Bonus ###

* Roles
* User Profile - (To set status, profile picture, title, location, etc.)
* @mentions
* Reactions
* Pinning
* Guest Users

