## `users`
|column|datatype|details|
|---|---|---|
|Username|string| |
|password_digest|string| |
|session_token|string| |

*(Possibly other fields like email)

authors
————
name
(Possibly demographic fields)

books_in_users_library
————
user_id
book_id

books_in_users_wishlist
————
user_id
book_id


books
————
Title
author_id
release_date

genre
————
genre_name

book_genres
————
book_id
genre_id

shopping_cart
————
(Not really sure how to do this part)

—tracking stats => frontend or backend?
	(eg most popular books, users most preferred genre, etc)
	-maybe do in a selector?
