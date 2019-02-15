# See Top Ten Book
## stakeholders
Borrower
## goals
Display the top ten books to the user, to give them quick access to such books.
## Triggers
When a user navigates to the home screen.
## Basic flow
 - Query the database for the top 10 ISBNs by borrows
 - Display them in a scroll-able view, with an image if available.
 - If the user clicks on one of them, go to the search page filtered to that ISBN. 
### Sub-flows
 - If images are available
      - If there is only one, pick it.
      - If there is more than one, pick the oldest (hopefully has the cover on it.
### Exceptional flows
 - If there are less than 10 books
     - show all the books sorted by popularity.