## Postgres Database Schema

### Users
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| session_token   | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

- index on `username, email, session_token, unique: true`
- `User has many Songs`

### Songs
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, indexed, unique, primary key |
| title       | string    | not null                               |
| artist_id   | integer   | not null, indexed, unique, foreign key |
| description | text      | optional                               |
| artist_name | string    | not null                               |
| genre_id    | integer   | not null, indexed, unique, foreign key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

- index on `artist_id, genre_id, unique: true`
- `artist_id belongs to User`
- `genre_id belongs to Playlist`
- `id belongs to User_id`

### Follows


