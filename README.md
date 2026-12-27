# html-tools

Small web tools by Jelle de Jong. Each one is a single HTML file that runs in your browser: nothing to install, no account, no server.

**Open them here: <https://hopsakee.github.io/html-tools/>**

That page lists every tool with a short description. The tools themselves are mostly in Dutch. They cover groundwater, land use and energy data, reviewing HTML and Markdown documents, planning a week, understanding AI, and a cycling trip through the Vosges.

## Use a tool

Open it from the page above, or download its `.html` file and open that in a browser.

- **Your data stays with you.** Files you open are read in the browser, not uploaded. Some tools remember your work in the browser's storage. That storage is not a backup, so export what you want to keep.
- **Some tools need internet**, even when downloaded: they load a chart or map library, or map images, from a public server. The Markdown Annotator can also read documents from GitHub.

## Markdown Annotator: reading the JSON export

For anyone, person or AI agent, who has to apply an export to the markdown file. Every annotation has a `location` that points into **the markdown source as it was loaded**, not into the text on screen:

```json
{
  "id": 6,
  "paragraph_id": "p-9",
  "location": {
    "exact": true,
    "start_line": 37, "start_column": 19,
    "end_line": 37, "end_column": 27,
    "before": "- M9: working for ",
    "source_text": "WDODelta",
    "after": " and others"
  },
  "kind": "suggestion",
  "text": "WDODelta",
  "replacement": "WDODelta or other clients"
}
```

- **Lines and columns count from 1.** `end_column` is exclusive: it is the column after the last character. Columns count Unicode code points, as Python does, so an emoji is one column. A byte order mark at the start of the file does not count.
- **`source_text`** is the raw markdown at that place. It can differ from `text`, which is how it looked on screen: a selection across bold text has `**` in it, and one across list items has line breaks and list markers. It can hold half of a pair, such as `a **bold`; `before` and `after` show the other half.
- **`before` and `after`** are the rest of the first and the last line.
- **Check the place before you edit.** Lines `start_line` to `end_line`, joined with `\n`, must equal `before + source_text + after`. If they do not, this is another version of the file; see `source`. Windows line endings are written as `\n` in the export.
- **Apply changes from the bottom of the file to the top.** All locations refer to the file before any change.
- **`exact: false`** means that the tool does not know the place inside those lines, and `source_text` holds the whole block. Look for `text` in it. If it does not occur exactly once, ask the reviewer instead of guessing. This happens in two cases: an annotation from an older export whose text occurs more than once in its paragraph, and a label in a Mermaid diagram that is not found exactly once in the diagram's code.

`paragraph_id` numbers the blocks of the document; a whole list or table is one block. The export repeats the short version of these rules in `location_help`. Exports from before `location` existed can still be loaded.

## Add or change a tool

[`AGENTS.md`](AGENTS.md) has all the rules, for people and AI agents alike. In short:

1. Put one self-contained `.html` file in the root, with a prefix: `work-`, `ccv-` or `util-`. No build step, no npm.
2. Describe it in [`tools.toml`](tools.toml).
3. Regenerate the index page with [uv](https://docs.astral.sh/uv/):

   ```bash
   uv run scripts/build_index.py
   ```

4. Commit the tool, `tools.toml` and `index.html` on a branch, and open a pull request. Merging to `main` publishes the site.

Two things to remember:

- **Never rename or move a tool.** Its filename is its web address, so existing links would break.
- **Never edit `index.html` by hand.** The script overwrites it.

The approach comes from Simon Willison's [write-up on HTML tools](https://simonwillison.net/2025/Dec/10/html-tools/).

## License

[MIT](LICENSE)
