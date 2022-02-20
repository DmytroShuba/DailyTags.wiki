# Supported features
DailyTags cannot render custom UI elements such as images, tables, etc. yet. It only processes text content for now.
Here's a list of supported Markdown tags. Please, pay close attention to tags missing implementation yet.

## Markdown
- Emphasis:
    - [x] Bold (`**`, `__`)
    - [x] Italic (`*`, `_`)
    - [x] Strike-through (`~~`)

- Headers:
    - [x] Header 1 (`#`)
    - [x] Header 2 (`##`)
    - [x] Header 3 (`###`)
    - [x] Header 4 (`####`)
    - [x] Header 5 (`#####`)
    - [x] Header 6 (`######`)

- Inline:
    - [x] Inline code(``` `` ```)
    - [ ] Code blocks (```ˋˋˋ```) (Experimental)
    - [ ] Blockquotes(`>`) (Experimental)

- Lists:
    - [x] Unordered(`-`, `*`)
    - [x] Ordered(`n.` where `n` is a number)
    - [ ] Checkboxes

- [x] Links
- [x] Space tag (`<br>`)
- [ ] Tables
- [ ] Images
- [ ] Divider(`---`)
- [ ] Nested tags

## HTML
By default, Markdown supports some of HTML tags along with its own ones. Here's a list of HTML tags supported by DailyTags:
- Emphasis:
  - [x] Bold (`<b>`, `<strong>`)
  - [x] Italic (`<i>`, `<em>`)
  - [x] Strike-through (`<s>`, `<strike>`)
  - [x] Highlight (`<mark>`)

- [x] Links

- Headers:
  - [x] Header 1 (h1)
  - [x] Header 2 (h2)
  - [x] Header 3 (h3)
  - [x] Header 4 (h4)
  - [x] Header 5 (h5)
  - [x] Header 6 (h6)
  
- Lists:
  - [x] Unordered (`<li>`)
  - [x] Ordered (`<ol>`)
  - [ ] Checkboxes