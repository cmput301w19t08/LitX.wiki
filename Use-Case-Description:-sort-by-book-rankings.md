# Rank books
## stake-holders
Owners, Borrowers
## related use cases
List my books (Owners), search for available books (borrowers)
## goals
Sort the list of books (either my books or search) by their popularity,
allowing the user to select more popular books.
## trigger
User requests to sort book by popularity on the my books activity.
## basic flow
 - Once the user has request the sort, sort the books by popularity.
 - Show the books in sorted order
### sub-flows
 - If two books have the same amount of page views and borrows
     - Sort them by ISBN
### exceptional flows
 - If there are no books
     - Do nothing.
