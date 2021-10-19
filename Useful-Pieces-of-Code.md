A place to share/keep track of any bits of code we use for the site that were in some way hard to figure out and/or otherwise not part of the basic "intro to markdown" documentation.

### Acronyms

To create an acronym pop-up, where hovering over an incidence of that acronym on the page results in a pop-up of the explanation. The following code is placed at the end of the page, and the pop-ups will be automatically generated for all preceding incidences of the acronym.
```
*[ACRONYM]: Explanation of what the acronym is
```

### Footnotes

To create an automatically numbered footnote in the text; when clicked, the number will redirect to the cross-coded footnote which appears at the bottom of the page.
```
[^footnotename]

[^footnotename]: This is the text of the footnote.
```
The first `footnotename` reference (without the colon and footnote text) goes in-text where you want the number to appear, the second (with the colon and footnote text) can be placed anywhere following the first reference (its position in the file does not affect the placement of the footnote on the final page).

### Table of Contents

To automatically generate a table of contents for a page, use the code below. The ToC will be based on the headers that appear in the page, and each item in the ToC will link to the relevant section within the page.

```
* This bullet point can say anything, as it will be replaced by the Table of Contents
{:toc}
```

If you do not want a heading to appear in the table of contents, put `{:.no_toc}` on the line following the heading:
```
### This heading should not appear in the ToC
{:.no_toc}
```