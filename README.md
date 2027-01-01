# practice-books

Practice books for [Music Stand](https://github.com/JanelleGlass/music-stand):
generated scales and sight-reading lines. Music Stand reads `books.json` and
keeps its copy of each PDF up to date.

## What goes here

- Only generated scales and sight reading.
- Never Suzuki or other published music.
- Never student names, goals or ratings.

Everything here can be read by anyone on the web.

## books.json

```json
{ "books": [ { "id": "my-scale-book", "name": "My Scale Book", "file": "my-scale-book.pdf", "sha256": "<of the PDF>", "pages": 36, "updated": "2027-01-03" } ] }
```

- `id` never changes: markings are kept by it. Small letters, numbers and `-`.
- `name` is what practice links use.
- `file` is a PDF next to `books.json`: letters, numbers, `-` and `_`, ending in `.pdf`.
- `sha256` is the PDF's SHA-256. Music Stand ignores a PDF that doesn't match it.
- Add new pages only at the end, and never reorder pages, so links and
  markings stay on the right page.
- Commit a changed PDF and its `books.json` entry together.
