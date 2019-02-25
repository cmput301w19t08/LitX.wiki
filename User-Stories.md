# User Stories.
See the project page for the guaranteed most recent changes.
User stories under Part 4 should be implemented by March 4
and user stories under part 5 should be implemented by April 1.

Each user story is attributed a point value from 1 to 4: 4 meaning that the app would not work without them,
3 meaning that the User Interface depends on them, or that they are necessary for the app to be fully presentable, 2 are things that improve the apps usability, 1s can be replaced by some other system and would not really damage the app.

Those marked as `wow` are extra factors, and are therefore only attributed one point.
If there is a second number, then there are at least that many user stories which depend on the completion of this user story to be completed.

Some of the high pointed (3) may appear in part 5, as they are not necessary for testing other parts. Some user stories attributed with low points may be presented in part 4 as they may aid in testing the other stories. 
## Part 4
US 01.01.01
`4:5` As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN), so that if I get a new book it can be borrowed and borrowers know what book it is.

US 01.03.01
`3:0` As an owner or borrower, I want a book to have a status of one of: available, requested, accepted, or borrowed, so that I can clearly see if I have the book currently or if someone wants it.

US 01.04.01
`3:1` As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers, so that I can keep track of my books and who has them.

US 01.06.01
`3:0` As an owner, I want to view and edit a book description in my books, so that I can make any changes necessary to the book description.

US 01.07.01
`3:0` As an owner, I want to delete a book in my books, so that if that book is no longer available to be borrowed I don't still get requests.

US 02.01.01
`4:7` As an owner or borrower, I want a profile with a unique username and my contact information, so that borrowers and owners can find my profile and contact me.

US 02.02.01
`3:0` As an owner or borrower, I want to edit the contact information in my profile, so that if my contact information changes other owners or borrowers can still contact me.

US 03.01.01
`2:1` As a borrower, I want to specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords, so that I can see all books matching my search that are available to be borrowed.

US 03.02.01
`1:0` As a borrower, I want search results to show each book not currently accepted or borrowed with its description, owner username, and status, so that I can contact the owner if the book seems interesting and is not with or promised to a different borrower.

US 04.01.01
`3:0` As a borrower, I want to request a book that is not currently accepted or borrowed, so that I can borrow the book from the owner to read.

US 04.03.01
`2` As an owner, I want to be notified of a request, so that I can decide if I want to loan the book out to the borrower.

US 06.02.01
`2` As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it, so that I don't need to manually confirm I have borrowed the book.

US 06.03.01
`3` As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username, so that I know which book to return to which owner.

US 07.02.01
`2` As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available, so that I don't need to manually confirm I have the book and that it is available.

## Part 5
US 01.02.01
`2:0` As an owner, I want the book description by scanning it off the book (at least the ISBN), so that I don't need to enter the book information by hand.

US 01.05.01
`2:0` As an owner, I want to view a list of all my books, filtered by status, so that I can easily view which books are available for borrowers, which are being borrowed, which have been accepted and which have been requested.

US 02.03.01
`2:0` As an owner or borrower, I want to retrieve and show the profile of a presented username, so that I can contact another owner or borrower.

US 04.02.01
`2:0` As a borrower, I want to view a list of books I have requested, each book with its description, and owner username, so that I can decide if I don't want to borrow a certain book anymore and contact the owner.

US 04.04.01
`1` As an owner, I want to view all the requests on one of my books, so that I can decide which borrower to lend the book to.

US 05.01.01
`1` As an owner, I want to accept a request on one of my books (any other requests are declined), so that one borrower is promised the book and other borrowers will not be waiting for the book.

US 05.02.01
`1` As an owner, I want to decline a request on one of my books, so that I don't have to lend the book to a borrower if I don't want to.

US 05.03.01
`2` As a borrower, I want to be notified of an accepted request, so that I can make plans with the owner to pick up the book.

US 06.01.01
`2` As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed, so that I don't need to manually enter the book has been borrowed.

US 07.01.01
`1` As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available, so that I don't need to manually mark the book as available.

US 08.01.01
`2` As an owner, I want to optionally attach a photograph to a book of mine, so that borrowers can view the cover and condition of the book.

US 08.02.01
`1` As an owner, I want to delete any attached photograph for a book of mine, so that if I feel the photo is irrelevant I can remove it or if there is a better photo I can change it.

US 08.03.01
`2` As an owner or borrower, I want to view any attached photograph for a book, so that I can take a closer look at the condition of the book.

US 09.01.01
`3:1` As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book, so that the borrower knows where to meet me.

US 09.02.01
`3:1` As a borrower, I want to view the geo location of where to receive a book I will be borrowing, so that I know where to meet the book owner.

`wow` As an owner or a borrower, I want to decide from a selection of time periods such that the analytics cover that period to filter out older series or to find out what books were most read over that period.

`wow` As an owner, I want to see a ranking of my books based on popularity so that I can see which of my book gets loaned most often.

`wow` As a borrower, I want to see the top 10 most popular books as soon as I enter the app.

`wow` As a borrower, I want to filter the books by owners who I have borrowed from before so that I can easily find owners that I can trust.

`wow` As a borrower, I want to order books by the number of times each book has been looked at recently so that I can know which book is more interesting.

`wow` As a borrower, I want to filter books that fellow readers are reading to give me suggestions about what books I might want to read next.