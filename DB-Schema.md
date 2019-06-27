##### Users: 
 [users](https://github.com/mschl0ss/laudable/wiki/DB-Schema#users) .
 [content_creators](https://github.com/mschl0ss/laudable/wiki/DB-Schema#content_creators)

##### Books:
 [books](https://github.com/mschl0ss/laudable/wiki/DB-Schema#books) . 
 [genre](https://github.com/mschl0ss/laudable/wiki/DB-Schema#genre)

#### Shopping Cart:
[shopping_cart](https://github.com/mschl0ss/laudable/wiki/DB-Schema#books)

##### Joins Tables:
 [books_in_users_library](https://github.com/mschl0ss/laudable/wiki/DB-Schema#books_in_users_library) .
 [books_in_users_wishlist](https://github.com/mschl0ss/laudable/wiki/DB-Schema#books_in_users_wishlist) . 
 [book_genres](https://github.com/mschl0ss/laudable/wiki/DB-Schema#book_genres) .
 [shopping_cart_books](https://github.com/mschl0ss/laudable/wiki/DB-Schema#shopping_cart_books)


## `users`
standard users table

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

#### Possibly other fields like email
 * index on username, unique: true
 * index on email, unique: true
 * index on session_token, unique: true

## `content_creator`
includes both authors and narrators

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|name|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on name, unique: true
* Possibly demographic fields

   eg on author's bday offer discounts

## `books`

|column|datatype|details|notes|
|---|---|---|---|
|id|integer|not null, primary key| |
|Title|string|not null, indexed, unique| |
|author_id|integer|not null, indexed| |
|narrator_id|integer|not null, indexed| |
|release_date|datetime|not null| |
|price_in_cents|integer|not null|will need to convert to $0.00 format|
|created_at|datetime|not null| |
|updated_at|datetime|not null| |

* indices on title, author_id & narrator_id, unique: true
* both author and narrator are from `content_creators`

## `genre`

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|genre_name|string|not null, unique, indexed |
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on genre_name, unique: true

## `shopping_cart`
|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on user_id

## `books_in_users_library`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|book_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* indices on user_id & book_id

## `books_in_users_wishlist`
joins table (users, books)

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|book_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* indices on user_id & book_id

## `book_genres`
joins table (books, genres)

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|book_id|integer|not null, indexed|
|genre_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* indices on genre_id & book_id

## `shopping_cart_books`
joins tables (shopping_cart, books)

|column|datatype|details|
|---|---|---|
|id|integer|not null, primary key|
|shopping_cart_id|integer|not null, indexed|
|book_id|integer|not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on shopping_cart_id, book_id