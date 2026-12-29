# markdown-table-formatter

A small, general-purpose tool for formatting Markdown tables. Paste an uneven Markdown table and get back a neatly aligned table that is easy to read and maintain in plain text.

## Features

- Aligns table columns automatically based on the widest cell in each column
- Normalizes spacing around cell contents and pipe characters
- Preserves left, center, and right alignment markers in the separator row
- Handles tables with missing trailing pipes
- Works on plain text, so it fits easily into editors, scripts, and documentation workflows

## Installation

Clone the repository:

```bash
git clone https://github.com/xw7c201/markdown-table-formatter.git
cd markdown-table-formatter
```

## Usage

Provide a Markdown table as input, for example:

```markdown
| Name | Description |
| --- | --- |
| apple | A fruit |
| banana | A longer description |
```

The formatter aligns the columns:

```markdown
| Name   | Description          |
| ------ | -------------------- |
| apple  | A fruit              |
| banana | A longer description |
```

## License

MIT
