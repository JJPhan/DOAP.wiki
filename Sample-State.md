```
{
    entities: {
        users: {
            1: {
                id: 151,
                username: "Samuel Oak",
                likers_id: 1511,
                list_owner_id: 15111
            },

            2: {
                id: 251,
                username: "Gary Oak",
                likers_id: 2511,
                list_owner_id: 25111      
            },

            3: {
                id: 363,
                username: "Deliah Oak",
                likers_id: 3633,
                list_owner_id: 36333
            }
        },

        genres: {

            1: {
                id: 25,
                genre_id: 252,
                genre_type: "2 spooky",
                description: "scary movies but spookier"
            },

            2: {
                id: 27,
                genre_id: 272,
                genre_type: "actiony",
                description: "movies with lotta action"
            }
        },

        video: {

            32: {
                id: 3910,
                title: "Johto Journeys",
                description: "Ash travels to Johto and does the same thing",
                rating: 4,
                genre_id: 92,
                video_id: 22
            }

            33: {
                id: 311,
                title: "Advance Challenge",
                description: "Ash does the same thing again but in Hoenn",
                rating: 2,
                genre_id: 93,
                video_id: 23
            }
        }

        my_list: {
            1: {
                id: 99,
                video_id: [3910, 311],
                list_owner_id: 151
            },

            2: {
                id: 31,
                video_id: [311, 3910],
                list_owner_id: 363
            }
        }

    }
    



    errors: {
        login: ["Incorrect username/password combination"]
    },

    session: { 
        currentUserId: 25 
    },

    ui: {
        loading: true / false
    }
}
```