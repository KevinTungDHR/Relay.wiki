### Postgresql Database Schema ### 
WIP

## Users ##

| column name     | data type | details                |
|-----------------|-----------|------------------------|
| id              | integer   | not null, primary key  |
| username        | string    | not null, unique index |
| display_name    | string    | not null               |
| password_digest | string    | not null               |
| session_token   | string    | not null, unique index |
| created_at      | datetime  | not null               |
| updated_at      | datetime  | not null               |

index on username, session_token, unique: true
has_many: subscriptions, messages

## Subscriptions ##

## Workspaces ##



## Channels ##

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

## Direct Chat ##

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_one_id  | integer   | not null, foreign key |
| user_two_id  | integer   | not null, foreign key |
| channel_id   | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

has_many messages

## Group Chat ##

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| channel_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Threads ##



## Messages ##

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | text      | not null              |
| author_id        | integer   | not null, foreign key |
| messageable_type | string    | not null              |
| messageable_id   | big int   | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

polymorphic associations to be used with dms, group_dms, threads and channels


### Bonus ###

* Roles
* @mentions
* Reactions
* Pinning
* Guest Users

