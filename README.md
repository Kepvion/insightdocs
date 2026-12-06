# InsightDocs — Real-Time Markdown Workspace

A distraction-free split-pane Markdown workspace with DOMPurify XSS sanitization, live telemetry, and LocalStorage persistence.

## Features

- **Sanitized Split-Pane Preview:** Renders Markdown with Marked.js and sanitizes HTML output via DOMPurify (with safe plain-text fallback offline).
- **Debounced Persistence:** Saves edits automatically to LocalStorage with live save-state feedback.
- **Live Metrics:** Tracks word count, character count, and estimated reading time.
- **Markdown Export:** Exports the active document as a `.md` file via Blob download with proper URL cleanup.

## Usage

Open `index.html` in any modern browser or serve the directory statically:

```bash
npx serve .
```
