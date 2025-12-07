# Time Picker Demo

A vanilla JavaScript time picker inspired by Google Calendar that accepts multiple time formats and normalizes them to a standard `h:mm AM/PM` format.

## Features

✅ **Flexible Input Formats** — Accept various time input styles:

- `1.30pm` — dot separator
- `1:30 pm` — colon separator with space
- `1pm` — hour only
- `1 30 pm` — space separators

✅ **Smart Normalization** — Automatically formats valid inputs to standard `h:mm AM/PM` (e.g., `1:30 PM`)

✅ **Real-Time Validation** — Live preview shows normalized time as you type

✅ **Auto-Replace on Blur** — When you leave the input field, it automatically replaces your text with the normalized value

✅ **Error Handling** — Clear error messages for invalid time entries

✅ **Default to AM** — If no am/pm indicator is provided, defaults to AM

## Technical Stack

- **HTML5** — Semantic structure with proper accessibility attributes
- **Vanilla JavaScript** — No frameworks or libraries, pure DOM manipulation
- **Tailwind CSS** — CDN-based utility styling for responsive design
- **No Dependencies** — Built completely from scratch without any 3rd-party time picker libraries

## How to Use

1. Open `index.html` in your browser
2. Type a time in any of the supported formats
3. See the normalized time preview in real-time
4. Click away or press Tab to auto-fill with the standardized format

## Input Validation Rules

- **Hours:** 1–12 (12-hour format)
- **Minutes:** 00–59
- **AM/PM:** Required in output, defaults to AM if omitted
- **Separators:** Accepts `.`, `:`, or space

## Example Inputs

| Input     | Output        |
| --------- | ------------- |
| `1.30pm`  | `1:30 PM`     |
| `1:30 pm` | `1:30 PM`     |
| `1pm`     | `1:00 PM`     |
| `1 30 pm` | `1:30 PM`     |
| `1:30`    | `1:30 AM`     |
| `invalid` | Error message |
