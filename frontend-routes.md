# Frontend Routes

### Component Hierarchy

* `Root`
    * `App`
        * `UserNav` (only renders if logged in)
        * `SiteNav` (only renders if logged in)
        * (main component)
        * `Footer`

### Main Component

* `/`
    * `NoSessionSplash`

    OR
    * `SessionSplash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/category/:categoryId`
    * `Subcategories`
        * `SubcategoryItem`
    * `BooksSlideshow`
        * `BookSlideshowItem`
* `/books/:bookId`
    * `BookShow`
* `/users/:userId/books`
    * `UserLibraryIndex`
        * `UserLibraryIndexItem`
* `/shoppingCart/:userId`
    * `ShoppingCart`

