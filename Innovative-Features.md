# Innovative Features

These are the parts of Kindly that go beyond what the module labs covered.

## Tailwind CSS

Every page is styled with Tailwind CSS v4 utility classes, instead of the Bootstrap used in the labs.

- **A small, consistent palette:** green for headings and main actions, stone greys for text, and a blue, amber or green badge for each shelf.
- **Hover and focus states** on every button and link, including a visible focus ring for keyboard users.
- **A responsive layout:** the book grid has two columns on a phone, three on a tablet and four on a wide screen. The navigation bar stacks on small screens, and the book form switches to two columns on wider ones.

## Animation with Motion

Kindly uses Motion (formerly Framer Motion) to make changes easy to follow.

- Every page fades and slides up when it opens.
- Book cards fade in. When you change tab or search, the remaining cards glide into their new places instead of jumping (the `layout` prop).
- When you delete a book, or move it off the tab you're viewing, its card shrinks and fades out (`AnimatePresence`).
- The green highlight on the shelf tabs slides from one tab to the next (`layoutId`).
- The stat cards on Home and Stats appear one after another.
- If your computer is set to reduce motion, Kindly keeps simple fades and leaves out the movement (`MotionConfig` with `reducedMotion="user"`).

## Shelves and one-click moves

Books live on three shelves, and tabs let you view one shelf at a time. One button on each card moves a book to the next shelf. The page doesn't reload, because Kindly updates the list of books in React state instead of fetching it all again.

## Editing and deleting

The labs covered reading data (GET) and adding it (POST). Kindly also edits books with PUT and removes them with DELETE, so it supports the full set of create, read, update and delete.

## Search and filters

You can search by title or author, filter by shelf, and click any genre or tag to filter by it. All the filtering happens in the browser from the one list of books, so results appear instantly.

## Reading stats

The Stats page works out totals from your books: books on each shelf, pages read, minutes listened and your average rating.

## Open Library, a second API

As well as its own REST API, Kindly uses the free Open Library API, which needs no key. **Find details** makes two requests:

1. A search by title and author returns the closest match, with its cover id, page count and subjects.
2. A request for that book's "work" record returns its description.

Kindly turns the cover id into an image link, takes up to five genres from the subjects (skipping labels like `nyt:…` and `award:…`), and fills in the fields that are still empty. It also finds a cover automatically when you save a book that doesn't have one.

## Formats and audiobooks

Each book is print, ebook or audiobook. Audiobooks record listening time in minutes instead of pages, and Stats counts their minutes separately from pages read.

## Details pages and filter links

Each book has its own page at `/books/:id`, which reads the book's id from the address with `useParams`. Genre and tag links put the filter in the address (for example `/shelf?genre=Fantasy`), so you can bookmark a filtered shelf.
