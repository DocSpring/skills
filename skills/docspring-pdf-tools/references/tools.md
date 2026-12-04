# The PDF tools' options

Every tool takes `input` (or `inputs` for `images_to_pdf`; `html_to_pdf` and `markdown_to_pdf` can take the document
itself instead), `metadata` and `expires_in`, as `SKILL.md` describes, plus
the options below. Leave out an option to get its default. Over MCP, each tool takes the same options by the same
names; over REST, send them in the JSON body of `POST /jobs/<tool>`.

## Contents

- [split_pdf](#split_pdf)
- [extract_pages](#extract_pages)
- [rotate_pages](#rotate_pages)
- [encrypt_pdf](#encrypt_pdf)
- [decrypt_pdf](#decrypt_pdf)
- [watermark_pdf](#watermark_pdf)
- [add_page_numbers](#add_page_numbers)
- [compress_pdf and flatten_pdf](#compress_pdf-and-flatten_pdf)
- [pdf_to_images](#pdf_to_images)
- [images_to_pdf](#images_to_pdf)
- [pdf_to_text](#pdf_to_text)
- [html_to_pdf](#html_to_pdf)
- [markdown_to_pdf](#markdown_to_pdf)
- [What the files are called](#what-the-files-are-called)

## split_pdf

| Option           | Takes                                    | Default |
| ---------------- | ---------------------------------------- | ------- |
| `pages_per_file` | 1 to 10000                               | 1       |
| `ranges`         | 1 to 100 page strings, one file for each |         |

Send one or neither, never both. `pages_per_file` makes files of that many pages, and the last one can have fewer.
`ranges` makes one file per range, in order, such as `["1-2", "3-z"]`; a page can be in more than one range. Either
way, a job makes at most 100 files. Each file's `pages` lists the input pages it holds.

```json
{
  "input": { "type": "url", "url": "https://example.com/contract.pdf" },
  "pages_per_file": 5
}
```

## extract_pages

| Option  | Takes                    | Default |
| ------- | ------------------------ | ------- |
| `pages` | a page string (required) |         |

The new PDF has the pages in the order you list them, so `3,1-2` moves page 3 to the front. A page can be listed
twice. Pages left out are removed. Up to 10,000 pages in all.

## rotate_pages

| Option  | Takes               | Default    |
| ------- | ------------------- | ---------- |
| `angle` | 90, 180, 270 or -90 | (required) |
| `pages` | a page string       | every page |

Degrees clockwise (-90 is anticlockwise), added to each page's current rotation: rotating a page that's already
turned 90 by another 90 turns it upside down.

## encrypt_pdf

| Option           | Takes                                                     | Default            |
| ---------------- | --------------------------------------------------------- | ------------------ |
| `user_password`  | 1 to 127 characters                                       | none: opens freely |
| `owner_password` | 1 to 127 characters                                       | random, unknown    |
| `permissions`    | `{"print", "copy", "modify", "annotate"}`, each a boolean | all `true`         |

AES-256. Passwords can't contain line breaks. `modify` covers changing the PDF, filling its forms and assembling its
pages; `annotate` covers comments. The job's `options` show the permissions but never the passwords.

```json
{
  "input": { "type": "submission", "id": "sub_1234567890abcdef01" },
  "user_password": "the user's password",
  "permissions": {
    "print": true,
    "copy": false,
    "modify": false,
    "annotate": false
  }
}
```

## decrypt_pdf

| Option     | Takes                                | Default |
| ---------- | ------------------------------------ | ------- |
| `password` | the user or owner password, 1 to 127 | none    |

The new PDF has no password and no permissions. Every other tool fails on a PDF that needs a password to open: run
`decrypt_pdf` first, then chain the other tool on its file.

## watermark_pdf

| Option      | Takes                              | Default                                         |
| ----------- | ---------------------------------- | ----------------------------------------------- |
| `text`      | 1 to 200 Windows-1252 characters   | (required)                                      |
| `font_size` | 6 to 300 points                    | the largest size up to 96 that fits on the page |
| `color`     | `#rrggbb`                          | `#888888`                                       |
| `opacity`   | 0.05 (faint) to 1 (solid)          | 0.25                                            |
| `angle`     | -180 to 180 degrees, anticlockwise | 45                                              |
| `layer`     | `over` or `under` the page content | `over`                                          |
| `pages`     | a page string                      | every page                                      |

The text can't contain line breaks. `under` puts it behind the page content, where an opaque page (a scan, a
full-page image) hides it: use `over` with a low `opacity` for scans. `angle: 0` runs the text straight across.

## add_page_numbers

| Option      | Takes                                                                                 | Default                  |
| ----------- | ------------------------------------------------------------------------------------- | ------------------------ |
| `text`      | 1 to 100 Windows-1252 characters, with `{page}` and `{total}`                         | `Page {page} of {total}` |
| `position`  | `bottom_center`, `bottom_left`, `bottom_right`, `top_center`, `top_left`, `top_right` | `bottom_center`          |
| `font_size` | 6 to 72 points                                                                        | 10                       |
| `start_at`  | 0 to 1000000: the first numbered page's number                                        | 1                        |
| `pages`     | the pages to number                                                                   | every page               |

`{page}` is the page's number and `{total}` the last number. To skip a cover page and number the rest from 1, send
`pages: "2-z"`.

## compress_pdf and flatten_pdf

No options. `compress_pdf` is lossless, and returns the PDF as it was when it can't be made smaller. `flatten_pdf`
draws form fields and annotations into the pages, so a viewer can't change them. It draws the values of a form that
leaves that to the reader, and fails, naming the fields, when a value can't be drawn with its field's font.

## pdf_to_images

| Option    | Takes                      | Default    |
| --------- | -------------------------- | ---------- |
| `format`  | `png` or `jpg`             | `png`      |
| `dpi`     | 36 to 300                  | 150        |
| `quality` | 1 (smallest) to 100 (best) | 90         |
| `pages`   | up to 100 pages            | every page |

Send `quality` only with `format: "jpg"`: with `png` the request is refused (422). At 150 DPI a Letter page is 1275 by 1650 pixels.
Each image's `pages` is the one page it shows, and its name ends with that page's number
(`contract-page-3.png`). For a submission's pages, `get_submission_pages` (REST:
`POST /submissions/{submission_id}/generate_files`) is free.

## images_to_pdf

| Option      | Takes                                        | Default |
| ----------- | -------------------------------------------- | ------- |
| `inputs`    | 1 to 100 PNG or JPEG images, in page order   |         |
| `page_size` | `fit`, `letter`, `legal`, `a3`, `a4` or `a5` | `fit`   |

`fit` makes each page the size of its image. A paper size puts each image on a page of that size, turned to landscape for a wide image, and shrinks the image to fit when it's larger than the page. The PDF is named after
the first image.

```json
{
  "inputs": [
    { "type": "url", "url": "https://example.com/scan-1.png" },
    { "type": "url", "url": "https://example.com/scan-2.jpg" }
  ],
  "page_size": "a4"
}
```

## pdf_to_text

| Option  | Takes         | Default    |
| ------- | ------------- | ---------- |
| `pages` | a page string | every page |

One `.txt` file, in reading order. There's no OCR, so a scanned page has no text. Over MCP, `pdf_to_text` returns the
first 100 KB of the text in `text`, and the link for the rest.

## html_to_pdf

| Option             | Takes                                                                                   | Default    |
| ------------------ | --------------------------------------------------------------------------------------- | ---------- |
| `html`             | the page's HTML, up to 10 MB (or a file of it as `input`, also up to 10 MB, never both) |            |
| `engine`           | `standard` or `chromium`                                                                | `standard` |
| `scale`            | 0.1 to 2, only with `engine: "chromium"`                                                | 1          |
| `page_size`        | `Letter`, `Legal`, `Tabloid`, `Ledger`, `CR80`, `A0` to `A6`                            | `Letter`   |
| `width`, `height`  | a custom page, both together and without `page_size`, such as `4in` and `6in`           |            |
| `landscape`        | `true` or `false`                                                                       | `false`    |
| `margin`           | `top`, `right`, `bottom`, `left`: lengths with a unit (`in`, `cm`, `mm`, `px`)          | `1in` each |
| `header_html`      | HTML for each page's top margin                                                         |            |
| `footer_html`      | HTML for each page's bottom margin                                                      |            |
| `print_background` | `true` or `false`: print what `html` or `body` sets as the page's background            | `false`    |

In a header or footer, an element with the class `pageNumber`, `totalPages` or `date` gets the page's number, the
number of pages or today's date. Give its text a `font-size`.

`standard` doesn't run JavaScript: a page with a `<script>` fails the job, with a message that says to use
`chromium`. Images, stylesheets and fonts the page links to are downloaded; on `standard`, a link that can't be
downloaded fails the job with a message naming it. The job's `inputs` and `options` never show the page again.

```json
{
  "html": "<html><body><h1>Invoice 42</h1></body></html>",
  "page_size": "A4",
  "margin": { "top": "20mm", "bottom": "20mm" },
  "footer_html": "<p style=\"font-size: 9pt\">Page <span class=\"pageNumber\"></span></p>"
}
```

## markdown_to_pdf

| Option     | Takes                                                                                | Default |
| ---------- | ------------------------------------------------------------------------------------ | ------- |
| `markdown` | the Markdown, up to 10 MB (or a file of it as `input`, also up to 10 MB, never both) |         |
| `css`      | CSS added after DocSpring's stylesheet for Markdown, so its rules win                |         |

And `html_to_pdf`'s page options: `page_size`, `width`, `height`, `landscape`, `margin`, `header_html`, `footer_html`
and `print_background`. It has no `engine` or `scale`. GitHub Flavored Markdown: tables, task lists, strikethrough and
raw HTML, but a `<script>` fails the job.

```json
{
  "markdown": "# Meeting notes\n\n- [x] Budget approved\n",
  "css": "h1 { font-family: Georgia, serif; }"
}
```

## What the files are called

A job names its files after its first input's `filename`: the one you send, or else the custom file's, the URL's or
the job file's name, or else the job's ID. Characters other than letters, numbers, `-` and `_` become `_`.
For example, `contract.pdf` makes `contract-1.pdf`, `contract-2.pdf`... from `split_pdf`, `contract-page-3.png` from
`pdf_to_images`, `contract.txt` from `pdf_to_text`, and `contract-rotated.pdf`, `contract-encrypted.pdf`,
`contract-watermarked.pdf` and so on from the other tools. `html_to_pdf` and `markdown_to_pdf` make `document.pdf`
from a document in the request, or `report.pdf` from a file called `report.html`. Send `filename` in the input to
choose the name.
