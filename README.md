# WhatsApp Chat Forensics

A browser-based viewer for WhatsApp chat exports. It loads an exported `.txt` chat file or a `.zip` export with media, parses messages locally, and presents them in a searchable case view.

## Features

- Import WhatsApp chat exports (`.txt` or `.zip`)
- View messages in a chat-style layout with media attachments
- Search and filter messages
- Case details and basic export metadata
- Local browser storage for saved cases
- JSON and CSV export options for reporting

## How it works

The app runs entirely in the browser. Uploaded exports are parsed client-side with JavaScript, and media files from ZIP exports are read in memory for display. Saved cases are stored locally in the browser using IndexedDB.

## Run locally

1. Clone this repository.
2. Open `index.html` in a modern web browser.

No build step or backend server is required.

## Usage notes

- Use the "Import chat export" option to load a `.txt` or `.zip` file exported from WhatsApp.
- For exports that include media, use the ZIP export option from WhatsApp.

## Intended use

This project is intended for legitimate forensic or investigative review of chat backups that you already have lawful access to.
