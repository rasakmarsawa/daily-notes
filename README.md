# Daily Notes

A simple, single-file web app for tracking daily notes. Add a date, time, description, and status, then manage and export your entries. All data is stored locally in your browser's `localStorage` — no server or build step required.

## Features

- Add notes with a date, time, description, and status
- Status options: **Planned**, **On Going**, **Complete**, and **Cancelled**, with color-coded badges
- Sort notes by date and time (newest first)
- Delete individual notes
- Export all notes to a CSV file
- Import notes from a CSV file
- Clear all notes with a confirmation prompt
- Responsive layout for mobile screens
- Auto-fills the date and time with the current values on page load

## Usage

Open `index.html` directly in a browser. No installation or server is needed.

1. Fill in **Date**, **Time**, and **Description**.
2. Select a **Status** from the dropdown.
3. Click **Add Note**. The new entry appears in the table.
4. Use the **Status** dropdown in any row to change its state.
5. Use **Export CSV** to download your notes or **Import CSV** to load a file.

## CSV Format

Exports and imports use this format:

```csv
Date,Time,Description,Status
2026-12-22,09:30,Wrote README,Complete
```

- `Description` may contain commas when wrapped in double quotes.
- The header row is required for imports.
- Rows with missing date, time, description, or status are skipped.

## Data Storage

Notes are stored in the browser's `localStorage` under the key `notes`. The data persists across page reloads but is tied to that browser and origin; clearing site data removes it. To reset everything, use **Clear All** or clear the site's stored data.

## Project Structure

```
.
├── index.html   # The complete app (HTML, CSS, and JavaScript)
└── README.md
```

## Notes and Limitations

- The app is intentionally dependency-free and runs from a static file.
- CSV parsing handles quoted fields and commas but does not support embedded newlines.
- Imported notes receive new IDs and are appended to existing notes.
- Export does not include note IDs.