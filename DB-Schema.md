##### Users: 

 [users](https://github.com/mschl0ss/laudable/wiki/Schema#users) |
 [content_creators](https://github.com/mschl0ss/laudable/wiki/Schema#content_creators)

##### Joins Tables:

 [books_in_users_library](https://github.com/mschl0ss/laudable/wiki/Schema#books_in_users_library) |
 [books_in_users_wishlist](https://github.com/mschl0ss/laudable/wiki/Schema#books_in_users_wishlist) |  
 [book_genres](https://github.com/mschl0ss/laudable/wiki/Schema#book_genres)

##### Books:
 [books](https://github.com/mschl0ss/laudable/wiki/Schema#books) |
 [genre](https://github.com/mschl0ss/laudable/wiki/Schema#genre) |


## `users`
standard users table

|column|datatype|details|
|---|---|---|
|id|integer| |
|Username|string| |
|password_digest|string| |
|session_token|string| |

#### Possibly other fields like email
 * index on username, unique: true
 * index on email, unique: true
 * index on session_token, unique: true



## `content_creator`
includes both authors and narrators

|column|datatype|details|
|---|---|---|
|id|integer| |
|name|string| |
* index on name, unique: true
* Possibly demographic fields
*** eg on author's bday offer discounts

## `books_in_users_library`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|id|integer| |
|user_id|integer| |
|book_id|integer| |

* indices on user_id & book_id

## `books_in_users_wishlist`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|id|integer| |
|user_id|integer| |
|book_id|integer| |

* indices on user_id & book_id

## `books`

|column|datatype|details|
|---|---|---|
|id|integer| |
|Title|string| |
|author_id|integer| |
|narrator_id|integer| |
|release_date|date|make sure this is the best datatype |

* indices on author_id & narrator_id, unique: true
* both author and narrator are from `content_creators`

## `genre`

|column|datatype|details|
|---|---|---|
|id|integer| |
|genre_name|string| |

## `book_genres`
joins table (books, genres)

|column|datatype|details|
|---|---|---|
|id|integer| |
|book_id|integer| |
|genre_id|integer| |

* indices on genre_id & book_id