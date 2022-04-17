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
has_many: workspaces, channels

## Workspaces ##


## Messages ##

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | text      | not null              |
| author_id        | integer   | not null, foreign key |
| messageable_type | string    | not null              |
| messageable_id   | big int   | not null              |
| channel_id       | integer   | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

polymorphic associations to be used with dms, group_dms, threads and channels