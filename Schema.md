## `users`
standard users table

|column|datatype|details|
|---|---|---|
|Username|string| |
|password_digest|string| |
|session_token|string| |

* Possibly other fields like email

## `authors`
how to do narrators?  separate table or just make this table into `creators`?

|column|datatype|details|
|---|---|---|
|name|string| |
* Possibly demographic fields
*** eg on author's bday offer discounts

## `books_in_users_library`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|user_id|integer| |
|book_id|integer| |

## `books_in_users_wishlist`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|user_id|integer| |
|book_id|integer| |


## `books`

|column|datatype|details|
|---|---|---|
|Title|string| |
|author_id|integer| |
|release_date|date|make sure this is the best datatype |

## `genre`

|column|datatype|details|
|---|---|---|
|genre_name|string| |

## `book_genres`

|column|datatype|details|
|---|---|---|
|book_id|integer| |
|genre_id|integer| |

## `shopping_cart`
(Not really sure how to do this part)
|column|datatype|details|
|---|---|---|
| | |


—tracking stats => frontend or backend?
	(eg most popular books, users most preferred genre, etc)
	-maybe do in a selector?
