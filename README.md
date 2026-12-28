# Libri

The books I have read, shown as a shelf of covers. One page: `index.html`.

## Add a book

1. Save the cover as `covers/<book-name>.jpg`. [Open Library](https://openlibrary.org) has most covers.
2. In `index.html`, copy a `<li class="book">` block into the shelf for the year you read the book. Update the cover path, image description and dimensions, title, and author.
3. Commit and push. GitHub Pages updates the site within a minute or two.

For a new year, add another `<ol class="shelf" data-year="2027" aria-label="Books read in 2027">` with that year's books. Libri adds the year button automatically and opens the latest year by default.
