
### Problem:
#### Current category implementation doesn't match Audible's system.  The changes to make are below.

* Books can in fact have multiple categories.  Currently each book just has a category_id, limiting them to one category.
* Each category is either a parent or a child, not both.  Each leaf node is an immediate child of a root node.
* Parent nodes are abstract, leaf nodes are concrete.  Only leaf nodes should appear in the joins table.

### Solutions:

1. Add a migration to create a joins table, **`book_categories`** that tracks `book_id` and `category_id`
2. Add migration to drop `category_id` column from `books` table.
3. Remove relevant validations and associations from models.
4. Change `seeds.rb` so that
    * **CATEGORIES:** Any given category is either a root or a leaf node.
    * **CATEGORIES:** Each root has many children.  Eg 50.
    * **BOOKS:** Remove `category_id` from `create` loop
    * **BOOK_CATEGORIES:** Seed sample data.  Only leaf nodes should be associated with a book.
5. Run `rails db:reset`.
6. Add model validations and associations for `book_categories`.
7. Add associations for `books` & `categories`.
8. Update wiki schema.
9. Update wiki sample state.
10. Consider if changes are needed for routes.