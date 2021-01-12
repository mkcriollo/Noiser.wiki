``` js

{
    entities: {
        user: {
           1: {
                id: 1,
                username: "ville",
                email: "daVille",
            }
           2: {
               id: 3,
               username: "Elton John",
               email: "Rocket_man"
           }
        },
        songs: {
            3: {
                id: 3,
                artist_id: 1
                title: "DARE"
                artist_name: "Gorillaz",
                description: "This song features the former Happy Mondays frontman Shaun Ryder. The main vocalist is Noodle (in reality the vocals are provided by back up singer Rosie Wilson).",
                length: 4.05
            }
        },
        playlist: {
            5: {
                id: 5,
                song_id: 3,
                user_id: 1,
                name: "Alternative Vibez"
            }
        },
        comments: {
           5: {
                id: 5,
                user_id: 1,
                song_id: 3,
                body: "What a Classic!"
            }
        },
        followers: {
            7: {
                id: 7,
                artist_id: 1,
            }
        },
        likes: {
            8: {
                id: 8
                artist_id: 1,
                song_id: 3,
                liked: true/false
                like_counter: 23
            }
        },
    },
    ui: {
        loading: true/false,
        modal: true/false
    }
    errors: {
        login: ["Incorrect username or password"],
        upload_song: ["Upload can not be empty, require file and title"]
    }
    session: {
        session: { currentUserId: 25 }
    }
}

```