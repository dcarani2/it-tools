# Data File Viewer

A browser tool that makes Andover Continuum building-controller `.dmp` dump files readable: a clickable tree of controllers and objects, item pages, sortable tables and search. It also opens XML, JSON, CSV, INI, logs, images and PDFs.

Everything runs in the browser. Files never leave the computer.

**Built:** December 2026, with AI assistance (Claude).
**Status:** working; tested against the files listed below.

## Why

Continuum dump files are plain text, but the original viewer wasn't available to the people who needed to read them, and the raw files are hard to read. The goal was a simple tool a non-technical person could open, drop a file on, and click through. Not a recreation of the vendor software. It was later broadened to other file types.

No real dump files or site data are included in this repository.

## Using it

Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari), then click **Open file…** or drag a file onto the page.

- **Parsed / Source** switches between what the viewer understood and the file exactly as written.
- The **sidebar** lists every item, grouped by type, by file order, or by location (`DeviceId`).
- **Item pages** show details, program text, what the item contains, and what refers to it.
- **Underlined names** link to the item they refer to.
- **Type tables** list every item of a type, sortable and filterable, with **Copy as CSV**.
- **Search** covers names, types, values and program text.

| File | What you get |
| --- | --- |
| Andover Continuum dump (`.dmp`) | Tree of controllers and objects, program code with links |
| XML, JSON | Tree that follows the file's nesting |
| CSV and other delimited text | One sortable table |
| INI | One item per section |
| Plain text, logs | Indented sections become items |
| Images | Preview and pixel size |
| PDF | Pages drawn as pictures, plus searchable page text |
| Other binary files | What the file is, what opens it, and any readable text |

## Security

The viewer treats every file as untrusted input:

- No HTML is built from file data; everything is escaped before it reaches the page.
- A Content-Security-Policy limits the page to loading from itself or cdnjs (for PDF.js) and blocks contact with any other server.
- PDF.js runs with `isEvalSupported:false`, so scripts inside PDFs never run.
- Nesting depth is capped and very long lines skip pattern matching, so crafted files can't hang the page.

It was tested against 13 deliberately malicious files: script-injection text in every field and the file name, nesting 20,000 to 100,000 levels deep, and 3-million-character lines. None ran code or made an outside request.

## What was tested

- Continuum dumps from 0.5 to 3 MB, including files with stray header and footer lines
- XML, JSON, a 50,000-row CSV, INI, logs
- Images; 1- and 3-page PDFs; a password-protected and a damaged PDF
- A fake crash dump and a 200 MB binary
- Phone, laptop and 1440p screen sizes

## How it's built

One HTML file with no build step. The only library is PDF.js (Mozilla, v6.4.299, Apache-2.0), included as `pdf.min.js` and `pdf.worker.min.js` and loaded only when a PDF is opened.

| Part | Look for |
| --- | --- |
| Continuum parser | `parseDump(text)`. Data-driven: any word that appears as `EndXxx` becomes a block keyword |
| Other readers | `parseJSON`, `parseXML`, `parseINI`, `parseCSV`, `parseText`, `parseBinary`, `readImage`, `readPdf` |
| Choosing a reader | `readAny()` and `load()` |
| Views | `renderHome`, `renderObj`, `renderType`, `renderSearch`, `renderSource` |

## What's left

- Test with more real-world Continuum exports from different controller models
- Export a single item or branch, not just whole type tables
- Package a fully offline single-file build with PDF.js inlined
