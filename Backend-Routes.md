## Backend Routes 

### Users
- `GET /api/users` - signup a user
- `GET /api/users/:id` - returns a specific user
- `PATCH /api/users/:id` - edit user profile

### Followers

- `POST /api/users/:id/followers` - User follows other user
- `DELETE /api/users/:id/followers` - User unfollows user 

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
- `POST /api/playlist/id/song_id` - add a song to the playlist 
- `DELETE /api/playlist/id/song_id` -delete a song from the playlist

### Comments
- `POST /api/songs/song_id/comments` - will create a new comment 
- `DELETE /api/songs/song_id/comments/id` - delete specific comment 

### Likes

- `POST /api/songs/song_id/like` - like a song 
- `DELETE /api/songs/song_id/like` - deletes a like (unlike)

### Session

- `POST /api/session/login` - logs in the user
- `DELETE /api/session/logouts` - logs a user out 



// Unsure where the login would go in frontend or backend routes (login will be a modal on the landing page)
// all comments will just appear when the song is render 


