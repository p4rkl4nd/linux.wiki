# Markdown Syntax Guide

This document demonstrates the various formatting options available in Markdown.

---

## Headings

Headings are created using `#` symbols. The number of `#` symbols determines the heading level.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

---

## Text Formatting

### Emphasis

| Style | Syntax | Result |
|-------|--------|--------|
| Bold | `**bold**` or `__bold__` | **bold** |
| Italic | `*italic*` or `_italic_` | *italic* |
| Bold and Italic | `***both***` or `___both___` | ***both*** |
| Strikethrough | `~~strikethrough~~` | ~~strikethrough~~ |

### Inline Code

Use backticks for `inline code`:

```markdown
Use backticks for `inline code`
```

---

## Lists

### Unordered Lists

Use `-`, `*`, or `+` for unordered lists:

```markdown
- Item one
- Item two
  - Nested item
  - Another nested item
- Item three
```

Result:

- Item one
- Item two
  - Nested item
  - Another nested item
- Item three

### Ordered Lists

Use numbers followed by periods:

```markdown
1. First item
2. Second item
3. Third item
   1. Nested numbered item
   2. Another nested item
```

Result:

1. First item
2. Second item
3. Third item
   1. Nested numbered item
   2. Another nested item

### Task Lists (GitHub Flavored Markdown)

```markdown
- [x] Completed task
- [ ] Incomplete task
- [ ] Another task
```

Result:

- [x] Completed task
- [ ] Incomplete task
- [ ] Another task

---

## Links

### Inline Links

```markdown
[Link text](https://example.com)
[Link with title](https://example.com "Title appears on hover")
```

Result: [Link text](https://example.com)

### Reference Links

```markdown
[Link text][reference]

[reference]: https://example.com
```

### Automatic Links

```markdown
<https://example.com>
<email@example.com>
```

---

## Images

```markdown
![Alt text](image-url.jpg)
![Alt text](image-url.jpg "Optional title")
```

### Reference-Style Images

```markdown
![Alt text][image-ref]

[image-ref]: image-url.jpg "Optional title"
```

---

## Blockquotes

Use `>` for blockquotes:

```markdown
> This is a blockquote.
> It can span multiple lines.
>
> > Nested blockquotes are also possible.
```

Result:

> This is a blockquote.
> It can span multiple lines.
>
> > Nested blockquotes are also possible.

---

## Code Blocks

### Fenced Code Blocks

Use triple backticks with an optional language identifier:

````markdown
```bash
#!/bin/bash
echo "Hello, World!"
ls -la
```
````

Result:

```bash
#!/bin/bash
echo "Hello, World!"
ls -la
```

### Indented Code Blocks

Indent with 4 spaces or 1 tab:

```markdown
    def hello():
        print("Hello")
```

---

## Tables

```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

Result:

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |

### Column Alignment

```markdown
| Left     | Center   | Right    |
|:---------|:--------:|---------:|
| aligned  | aligned  | aligned  |
| text     | text     | text     |
```

Result:

| Left     | Center   | Right    |
|:---------|:--------:|---------:|
| aligned  | aligned  | aligned  |
| text     | text     | text     |

---

## Horizontal Rules

Create horizontal lines with three or more `-`, `*`, or `_`:

```markdown
---
***
___
```

---

## Line Breaks

End a line with two or more spaces for a line break, or use `<br>`:

```markdown
Line one with two spaces at the end
Line two

Line one<br>Line two
```

---

## Escaping Characters

Use backslash to escape special characters:

```markdown
\* Not italic \*
\# Not a heading
\[Not a link\]
```

Result:

\* Not italic \*
\# Not a heading
\[Not a link\]

Characters that can be escaped:

```
\ ` * _ { } [ ] ( ) # + - . ! |
```

---

## HTML in Markdown

Most Markdown parsers allow inline HTML:

```markdown
<div style="color: blue;">
  This text is blue using HTML.
</div>

<details>
<summary>Click to expand</summary>
Hidden content here.
</details>
```

---

## Footnotes (Extended Syntax)

```markdown
Here is a sentence with a footnote.[^1]

[^1]: This is the footnote content.
```

---

## Definition Lists (Extended Syntax)

```markdown
Term
: Definition of the term

Another Term
: Another definition
```

---

## Summary

| Element | Syntax |
|---------|--------|
| Heading | `# H1` `## H2` `### H3` |
| Bold | `**text**` |
| Italic | `*text*` |
| Blockquote | `> text` |
| Ordered List | `1. item` |
| Unordered List | `- item` |
| Code | `` `code` `` |
| Horizontal Rule | `---` |
| Link | `[text](url)` |
| Image | `![alt](url)` |

---

## Resources

- [CommonMark Specification](https://commonmark.org/)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)
- [Markdown Guide](https://www.markdownguide.org/)
