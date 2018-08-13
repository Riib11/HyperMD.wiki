HyperMD is meant to be a versatile markdown dialect meant to cater to the web, along with a few other useful tweaks. Below is all the information you need to get started.

## Text Formatting

- Paragraphs are separated by line returns.

## Styles

- headers: `# header 1`, `## header 2`, ..., `##### header 5`
- italic: `_ italic _`
- bold: `* bold *`
- code inline: \` code inline \`
- math inline: `$ math inline $`

## Line-tags

A line-tag goes on a line by itself and is not rendered in the resulting html document, but instead modifies it or includes head tag.

- style: `::style style.css` (include css file)
- script: `::script script.js` (include js file)
- highlight: `::highlight default` (choose highlightjs theme)

## Blocks

The 'starts' and 'ends' of a block must be on its own line.

- code block:
  - start: \`\`\` language_name
  - end: \`\`\`
- math block:
  - start: `$$`
  - end: `$$`
- style block: (css)
  - start: `::style{`
  - end: `::}`
- script block: (js)
  - start: `::script{`
  - end: `::}`

## Special Elements

- image: `% image_src alt_text %` (must be on its own line)
- link: `@ link_src link_name @`

## Math

HyperMD imbeds [MathJax](https://www.mathjax.org/) into your html document, applied to the math inlines and blocks.

## Syntax Highlighting

HyperMD makes use of [Highlighjs](https://highlightjs.org/) to syntax highlight the code blocks, but not code inlines. To activate highlightjs, make sure to use `::highlight default` (or replace 'default' with your favorite highlighting theme) to set the highlight style, and the rest should happen automatically.