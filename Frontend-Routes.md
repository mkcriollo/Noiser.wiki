- `Root`
  - `App`
    - `PlayBar` (only when you play music and not available when you logout)
    - `NavBar`
    - `Footer`
    - `Main content` (unsure if this stays here since it wont always be there like the rest)

This is the landing page where you will be redirect to if your not login 
Unsure if I will need a route for the login if its going to be a modal on the same route as the landing page

- `/`
  - `splash` (landing page)
- `login`
  -`sessionForm`
- `signup`
  -`sessionForm`
- `/discover`
    - `songIndex`
       - `SongIndexItem` 
- `/song/:id`
  - `songShow`
    - `SongIndexItem`
- `/artist/:id`
    - `ArtistComponent`
    - `Songs`
      - `SongIndexItem`
    - `Photo`
    - `Playlist`
    - `Likes` 
    - `Comment`
- `/upload`
  - `SongForm`




  