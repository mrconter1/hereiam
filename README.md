# HereIAm

A desktop app for searching your own documents by meaning instead of exact words.

## What it does

You pick a folder, HereIAm indexes the text files in it, and you can then type a question in plain language and get the most relevant passages back, with a viewer that highlights the match in the document.

How it works:
- Scans a folder for `.txt`, `.md`, `.js`, `.html`, `.css` and `.json` files.
- Splits each file into chunks (paragraph level by default).
- Creates embeddings with [sentence-transformers](https://www.sbert.net/) (`all-MiniLM-L6-v2`, or the smaller `paraphrase-MiniLM-L3-v2` in development) and stores them in a FAISS index.
- Keeps document and chunk metadata in SQLite, in a `hereiam` folder under your app data directory.

The UI is Electron with React and Material UI. The embedding and search steps run as Python scripts that the app starts.

## Status

Personal prototype, built and tested on Windows. The `npm start` script calls `node_modules\.bin\electron.cmd`, so it is Windows only as written.

## How to run

You need Node.js and Python 3 with `pip` on the path. On first start the app runs `pip install --user sentence-transformers numpy scikit-learn faiss-cpu`.

```bash
npm install
npm start
```

`run-app.bat` does the same `npm start`. `npm run build` builds an installer with electron-builder into `release/`.

## Layout

- `hereiam-main.js` - Electron main process and IPC handlers (scan, search, read file)
- `src/main/fileSystem.js` - scanning, chunking, embeddings, FAISS and SQLite
- `src/renderer/` - React UI
