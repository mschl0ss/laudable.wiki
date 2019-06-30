
## Stuff I dont know (not an exhaustive list)

### Can i have multiple routes going to the same place
Given these two routes:

1 `GET /api/books/:categoryId` - returns all books of a given category

2 `GET /api/books/:bookId` - returns a given book

Does this work?  How would I differentiate between the two
 requests? Since they'd be coming in along the same route with a wildcard, they'd
 look identical.

*current design in backend_routes*
:`/books/:categoryId/books`

### How do I implement search?
Frontend routes?
What ajax calls?

### How much home page stuff to do?

### When to implement footer?

### Drop down for 'Browse' is just css?  or modal?

### ActiveStorage, how does it work?

### Implement suggested books?  Best Sellers? New Releases?

tracking stats => frontend or backend?
maybe do in a selector?  maybe easier to do in backend because I'll have access to rails methods?

### shopping cart implementation?
Can we walk through the high level strategy?

### Alternate name ideas: 
Flawdable?  