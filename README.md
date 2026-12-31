# pdfpg

Open a PDF in the browser at a specific page, from a link. Hosted with GitHub Pages.

## Link format

```
https://<user>.github.io/pdfpg/view.html?pdf=bailey.pdf&page=10
```

- `pdf` is the name of a PDF in the top folder of this repo (default `bailey.pdf`).
- `page` is the page number the viewer shows (1 = the first page, which is the printed page number + 1 for `bailey.pdf` because of the cover and contents).

## Add another PDF

Copy the PDF into the top folder, commit, push, and link with `view.html?pdf=<file name>.pdf&page=N`.

## Credits

- `bailey.pdf`: "CS 161P Computer Science 1 with Python" by Jim Bailey, editor Tina Majchrzak, licensed CC BY-NC-SA 4.0. Included unmodified.
- `pdfjs/`: [PDF.js](https://github.com/mozilla/pdf.js) 6.5.438 by Mozilla, Apache-2.0 (see `pdfjs/LICENSE-pdfjs.txt`).
