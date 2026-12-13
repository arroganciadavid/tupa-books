# Tupa books

Public-domain Ellen G. White books for the Tupa (IMS Digital) app. Each book is
the text of an old printing (1930 or earlier) from a library scan at archive.org,
cleaned for reading in the app. This repository holds only these public-domain
files. It is public so members can download the books for free.

- `catalog.json`: the list of books the app reads.
- `books/<id>.json.gz`: one book (chapters and paragraphs, with the printed page numbers).
- `covers/<id>.jpg`: a small copy of the old printing's own cover (optional).
- `shelves` in `catalog.json`: the categories members see (Jesus and Salvation,
  Youth and Children, Health, ...), in order, each with its books in order. A book
  not in any category shows under "More books" until you add it to one.

## How to add a book

1. Make the files with `scripts/make_egw_books.py` in the app's repository. It
   writes the book, its cover, and its entry in `catalog.json` here.
2. Push this repository to GitHub (or upload the files and paste the new
   `catalog.json` on github.com).
3. Open Tupa Admin > Books > Ellen G. White. The new book is listed there,
   hidden. Turn it on and members see it. No new app release is needed.

Never change a book's `n` in `catalog.json`: members' bookmarks and notes use it.

## Game words

`games/words.json` holds the words and clues for the Tupa Bible crossword and
word search. Add a word or fix a clue there, and phones pick it up the next
time Tupa opens (from version 1.0.19). Each entry: `word` (one word, capital
letters A-Z, 3 to 15 letters), `clue`, and `ref` (the King James verse where
the word is found). Words the app already has can be left out; an entry with
the same word replaces its clue.
