# Using Kindly

The navigation bar at the top of every page links to **Home**, **Shelf**, **Add book** and **Stats**. The link for the page you're on is highlighted in green. Clicking **Kindly** on the left also takes you home.

## Home

Home gives you a quick look at your reading.

![The home page, with the number of books on each shelf and the books being read now](images/home.png)

- **Add a book** and **Go to my shelf** take you straight to those pages.
- **Your shelves** shows how many books are on each shelf.
- **Reading now** lists the books on your Reading shelf. Click one to open its details page.

If you have no books yet, Home asks you to add your first one.

## Shelf

The Shelf page shows every book you're tracking as a grid of cards, newest first.

![The shelf page, with the shelf tabs, the search box and four book cards](images/shelf.png)

### Book cards

Each card shows:

- the cover, or the title on a green background if the book has no cover
- a coloured badge for its shelf: blue for Want to read, amber for Reading and green for Finished
- the title and author
- the star rating, for finished books that have one
- the format and length, for example "Print · 320 pages" or "Audiobook · 540 min"

Click the cover or the title to open the book's details page.

### Moving a book to the next shelf

Each card has one button that moves the book forward:

- A book on **Want to read** has **Start reading**, which moves it to Reading.
- A book on **Reading** has **Mark as finished**, which moves it to Finished.
- Finished books have no move button, because Finished is the last shelf.

The card updates straight away, without reloading the page. To move a book backwards, for example to read it again, click **Edit** and choose a different shelf.

### Editing and deleting

- **Edit** opens the book in the edit form.
- **Delete** asks you to confirm, then removes the book for good.

### Shelf tabs

The tabs above the grid are **All**, **Want to read**, **Reading** and **Finished**. Click one to see only the books on that shelf.

### Search

Type in the search box to filter by title or author as you type. Capital letters don't matter, and part of a name is enough: "tolk" finds Tolkien. Search works together with the tabs, so you can search just your Finished books.

### Genre and tag filters

On a book's details page, click a genre or tag to see every book on your shelf that has it. The Shelf page then says "Only showing books with genre: …" (or tag). Click **Clear filter** to see all your books again. The tabs and search still work while a filter is on.

## Add book

Fill in the form and click **Add book**. You go back to the Shelf, where the new book is first.

![The empty add book form, with the Find details button under the title and author](images/add_book.png)

| Field | Notes |
|---|---|
| Title and Author | Required |
| Format | Print, Ebook or Audiobook |
| Pages or Listening time (minutes) | Print books and ebooks ask for pages. Audiobooks ask for listening time in minutes instead. |
| Shelf | Want to read, Reading or Finished |
| Rating | Only appears when the shelf is Finished. Click a star to rate, and click the same star again to clear it. |
| Description | A short summary of the book |
| Genres | What the book is, for example "Fantasy, Classics" |
| Tags | Your own labels, for example "Book club, Borrowed" |

Separate genres and tags with commas. Kindly trims the spaces and skips empty entries, so "Fantasy, , Classics " is saved as two genres.

### Find details

Once you've typed a title and an author, click **Find details**. Kindly searches Open Library and fills in:

- the cover, with a small preview next to the button
- the number of pages
- a description
- up to five genres

It only fills fields that are still empty, so it never overwrites anything you typed. A message under the button tells you whether it worked. If there's no match, check the spelling and try again.

### Covers

There is no field for typing in a cover image link, because covers come from Open Library. If you save a book without clicking **Find details**, Kindly looks for a cover as it saves. If Open Library has no cover for the book, it's saved without one and its card shows the title instead.

## Book details

Click a book's cover or title on the Shelf, or a book under **Reading now** on Home, to open its details page. It shows:

- the cover, shelf badge, title, author and rating
- the description
- the format, the length and the date you added the book
- its genres and tags, which you can click to filter the shelf

![The details page for Abaddon's Gate, with its description, format, length, genres and tags](images/book_details.png)

**Edit book** opens the edit form, and **← Back to shelf** takes you back to the Shelf.

## Edit book

The edit page uses the same form as Add book, filled in with the book's current details. Change what you need and click **Save changes**. You go back to the Shelf.

Use Edit to:

- rate a finished book
- move a book to any shelf, including backwards
- add tags, such as "Book club"
- fix a typo in the title or author

**Find details** works here too, and it still only fills empty fields.

## Stats

The Stats page sums up your reading.

![The stats page, with shelf totals, pages read, minutes listened and average rating](images/stats.png)

**Shelves**

- **All books**, plus the number of books on each of the three shelves

**Finished books**

- **Pages read**: the pages of every finished print book and ebook
- **Minutes listened**: the listening time of every finished audiobook
- **Average rating**: the average of your rated finished books, to one decimal place. It says "None yet" until you rate a book.

Only finished books count towards this group, so a half-read book doesn't add its pages.
