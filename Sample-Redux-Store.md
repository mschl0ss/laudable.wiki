## Notes

```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'jsmith',
                email: 'j@smith.com'
            },
            2: {
                id: 2,
                username: 'jdoe',
                email: 'j@doe.com'
            },
        },
        contentCreators: {
            1: {
                id: 1,
                name: 'Patrick Rothfuss',
                createdBooks: [1]
            },
            2: {
                id: 2,
                name: 'Frank Black',
                createdBooks: [1]
            },
            3: {
                id: 3,
                name: 'Alan Moore',
                createdBooks: [2]
            },
            4: {
                id: 4
                name: 'Kim Deal',
                createdBooks: [2]
            }
        },
        books: {
            1: {
                id: 1,
                title: 'Name of the Wind',
                authorId: 1,
                narratorId: 2,
                releaseDate: '1/1/2000'
            },
            2: {
                id: 2,
                title: 'Swamp Thing',
                authorId: 3,
                narratorId: 4,
                releaseDate: '1/1/1980'
            },

        },
        genres: {
            1: {
                id: 1,
                genreName: 'Fantasy'
            },
            2: {
                id: 2,
                genreName: 'Horror'
            }
        },
        shoppingCart: {
            1: {
                id: 1,
                userId: 1
            },
            1: {
                id: 2,
                userId: 5
            },
        },
        booksInUserLibrary: {
            1: {
                id: 1,
                userId: 1,
                bookId: 1
            }
            2: {
                id: 2,
                userId: 3,
                bookId: 2
            }
        },
        booksInUserWishlist: {
            1: {
                id: 1,
                userId: 1,
                bookId: 3
            }
            2: {
                id: 2,
                userId: 2,
                bookId: 5
            }
        },
        bookGenres: {
            1: {
                id: 1,
                bookId: 1,
                genreId: 1
            },
            2: {
                id: 2,
                bookOd: 2,
                genreId: 2
            },
        },
        shoppingCartBooks: {
            1: {
                id: 1,
                shoppingCartId: 1,
                bookId: 2,
            },
            2: {
                id: 2,
                shoppingCartId: 1,
                bookId: 1
            },
        }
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