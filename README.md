# InsightDocs — Real-Time Markdown Workspace

A distraction-free split-pane Markdown workspace with DOMPurify XSS sanitization, live telemetry, and LocalStorage persistence.

## Features

- **Sanitized Split-Pane Preview:** Renders Markdown (headings, lists, tables, links, code blocks) with Marked.js and sanitizes HTML via DOMPurify with plain-text fallback offline.
- **Immediate & Debounced Persistence:** Saves edits to LocalStorage automatically (plus `Ctrl/Cmd + S` quick save, Clear, and Reset Sample controls).
- **Live Metrics:** Tracks accurate word count, character count, and reading time (`0 min` when empty).
- **Export & Copy:** Copies sanitized HTML output or exports `.md` via Blob download with proper URL cleanup.

## Usage

Open `index.html` in any modern browser or serve the directory statically:

```bash
npx serve .
```
