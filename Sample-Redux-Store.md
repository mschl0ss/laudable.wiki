## Notes
- should contentCreators have an array that stores authored/narrated books?

## Sample state.store
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'jsmith'
            },
            2: {
                id: 2,
                username: 'jdoe'
            },
        },
        contentCreators: {
            1: {
                id: 1,
                name: 'Patrick Rothfuss'
            },
            2: {
                id: 2,
                name: 'Frank Black'
            },
            3: {
                id: 3,
                name: 'Alan Moore'
            },
            4: {
                id: 4
                name: 'Kim Deal'
            }
        },
        booksInUsersLibrary: {
            1: {
                id: 1,
                user_id: 1,
                book_id: 1
            }
            2: {
                id: 2,
                user_id: 3,
                book_id: 2
            }
        },
        booksInUsersWishlist: {
            1: {
                id: 1,
                user_id: 1,
                book_id: 3
            }
            2: {
                id: 2,
                user_id: 2,
                book_id: 5
            }
        },
        books: {
            1: {
                id: 1,
                title: 'Name of the Wind',
                author_id: 1,
                narrator_id: 2,
                release_date: '1/1/2000'
            },
            2: {
                id: 2,
                title: 'Swamp Thing',
                author_id: 3,
                narrator_id: 4,
                release_date: '1/1/1980'
            },

        },
        genres: {
            1: {
                id: 1,
                genre_name: 'Fantasy'
            },
            2: {
                id: 2,
                genre_name: 'Horror'
            }
        },
        bookGenres: {
            1: {
                id: 1,
                book_id: 1,
                genre_id: 1
            },
            2: {
                id: 2,
                book_id: 2,
                genre_id: 2
            },
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    },
    session: { currentUserId: 897 }
}
```