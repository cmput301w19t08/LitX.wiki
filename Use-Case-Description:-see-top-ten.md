# See Top Ten Book
## stakeholders
Borrower
## Triggers
When a user navigates to the home screen.
## Basic flow
 - Query the database for the top 10 ISBNs by borrows
 - Display them in a scroll-able view, with an image if available.
### Sub-flows
 - If images are available
      - If there is only one, pick it.
      - If there is more than one, pick the oldest (hopefully has the cover on it.
### Exceptional flows
 - If there are less than 10 books
     - show all the books sorted by popularity.