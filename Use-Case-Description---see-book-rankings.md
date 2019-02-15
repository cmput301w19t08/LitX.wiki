# Rank books
## stake-holders
Owners
## related use cases
list my books
## trigger
User requests to sort book by popularity on the my books activity.
## basic flow
 - Once the user has request the sort, sort the books by popularity.
 - show the books in sorted order
### sub-flows
 - If two books have the same amount of pageviews and borrows
     - sort them by ISBN
### exceptional flows
 - If there are no books
     - do nothing.
