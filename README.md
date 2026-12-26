# html-tools

Small web tools by Jelle de Jong. Each one is a single HTML file that runs in your browser: nothing to install, no account, no server.

**Open them here: <https://hopsakee.github.io/html-tools/>**

That page lists every tool with a short description. The tools themselves are mostly in Dutch. They cover groundwater, land use and energy data, reviewing HTML and Markdown documents, planning a week, understanding AI, and a cycling trip through the Vosges.

## Use a tool

Open it from the page above, or download its `.html` file and open that in a browser.

- **Your data stays with you.** Files you open are read in the browser, not uploaded. Some tools remember your work in the browser's storage. That storage is not a backup, so export what you want to keep.
- **Some tools need internet**, even when downloaded: they load a chart or map library, or map images, from a public server. The Markdown Annotator can also read documents from GitHub.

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
