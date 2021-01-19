## Postgres Database Schema

### Users
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| age             | integer  | not null, indexed         |
| gender          | string   | not null                  |
| display_name    | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |


- index on `username, email, session_token, age, display_name`
- unique on `username, email, session_token, unique: true`
- has_many `:songs`,`:comments`,`:likes`,`:playlist`

### Songs
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, indexed, unique, primary key |
| title       | string    | not null                               |
| artist_id   | integer   | not null, indexed, unique, foreign key |
| song_id     | integer   | not null,indexed, unique, foreign_key  |
| description | text      | optional                               |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

- index on `artist_id, genre_id, unique: true`
- belongs_to `:artist_id`

### Playlists
| column name | data type | details                                  |
|-------------|-----------|------------------------------------------|
| id          | integer   | not null, primary key                    |
| song_id     | integer   | not null, indexed, foreign key, unique   |
| user_id     | integer   | not null, indexed, foreign key, unique   |
| name        | string    | not null                                 |
| created_at  | datetime  | not null                                 |
| updated_at  | datetime  | not null                                 |

- has_many `:song_id`
- belongs_to `:user_id`
- Index `song_id`, `user_id` unique

### Comments
| column name       | data      | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| parent_comment_id | integer   | optional              |
| commenter_id      | integer   | not null              |
| song_id           | integer   | not null foreign key  |
| body              | text      | not null              |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |

- `song_id` for Songs
- `commenter_id` for User
-  index `parent_comment_id`, `song_id` 

### Followers
| column name | data     | details                       |
|-------------|----------|-------------------------------|
| id          | integer  | not null, primary key         |
| followee_id | integer  | not null, indexed,foreign_key |
| follower_id | integer  | not null, indexed,foreign_key |
| created_at  | datetime | not null                      |
| updated_at  | datetime | not null                      |

- `followee.id` and `follower_id` are User
- index `followee_id, follower_id` unique

### Likes
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| artist_id    | integer   | not null, indexed, foreign key |
| song_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

- belongs_to `:artist_id` `:song_id`
- index `artist_id`, `song_id` unique


// artist name will be taken from an association 
// song length will be taken from the attached file
// song liker will be done by a query
// song liked will be track if it exists than its liked if not than its not liked 