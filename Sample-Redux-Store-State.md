```javascript

{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'jsmith',
                libraryBookIds: [1,3,5],
                wishListBookIds: [7,9,11]
            },
            2: {
                id: 2,
                username: 'jdoe',
                libraryBookIds: [2,3],
                wishListBookIds: [15,16,17]
            },
        },
        content_creators: {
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
        books_in_users_library: {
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
        books_in_users_wishlist: {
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
        book_genres: {
            1: {
                id: 1,
                book_id: 1,
                genre_id: 1
            },
            2: {
                id: 2,
                book_id: 2,
                genre_id: 2
            }
        }
    }
    ui: {

    }
    errors: {

    }
}


```