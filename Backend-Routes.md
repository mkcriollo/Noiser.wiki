## Backend Routes 

### Users
- `GET /api/users` - signup a user
- `GET /api/users/:id` - returns a specific user
- `PATCH /api/users/:id` - edit user profile

### Followers

- `POST /api/users/:id/follow_id` - User follows other user
- `DELETE /api/users/:id/follow_id` - User unfollows user 

### Songs

- `GET /api/songs` - returns all songs
- `POST /api/songs` - upload a song
- `GET /api/songs/:id` - return a specific song
- `PATCH /api/songs/:id` - edits a song
- `DELETE /api/songs/:id` - deletes the song 

### Playlists

- `GET /api/playlists/id` - get specific playlist  
- `POST /api/playlists` - create playlist
- `DELETE /api/playlists/id` - deletes a playlist
- `PATCH /api/playlists/id` - edit a playlist

### Comments
- `GET /api/songs/song_id/comments` - get all comments under a song
- `POST /api/songs/song_id/comments` - will create a new comment 
- `DELETE /api/songs/song_id/comments/id - delete specific comment 

### Likes

- `POST /api/songs/song_id/like` - like a song 
- `DELETE /api/songs/song_id/like` - deletes a like (unlike)



// Unsure where the login would go in frontend or backend routes (login will be a modal on the landing page)

