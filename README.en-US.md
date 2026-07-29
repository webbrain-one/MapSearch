# MapSearch User Guide

## Introduction

MapSearch is a POI (Point of Interest) retrieval and export tool based on AutoNavi (Gaode) Map Web Services. It supports region filtering by province/city, keyword queries, paginated crawling, and exporting results to CSV.

## Running Environment

- Windows 10/11
- Python 3.10+
- A valid AutoNavi Map API Key is required (entered in the interface)

## Quick Start

1. Install dependencies (provided via `pyproject.toml`):
   - Use `uv`, `pip`, or other installation methods.
2. Run the application:
   - Double-click to run, or via command line: `python main.py`
3. Enter your AutoNavi Web Service Key in the top input box.
4. Click the "Load Province/City" button:
   - The tool prioritizes the province/city cache in the local `config.json`;
   - To update, clicking the button will load from the remote source and write to the local configuration.
5. Click a province name in the left-hand list to display its cities on the right; check the cities you wish to search.
6. Enter keywords and start the search. Results will be displayed in real-time on the right and can be exported to CSV.

## Main Features

- City Selection
  - The province list supports tri-state checkboxes: unchecked, partially checked, and checked.
  - Clicking a province name only toggles the city display on the right and does not change the check status.
  - The city list on the right displays all cities for the current province and can be checked individually.
- Keyword Retrieval
  - Fetches POIs page by page, displaying them in real-time in the right panel.
  - Supports pausing, resuming, and stopping the query.
- Export
  - Real-time Export: New data is appended to the CSV during the retrieval process.
  - Save As Export: Exports the summary of all captured results to a CSV.

## Export Rules (CSV)

- Field Selection: Exports only include fields checked in "Field Settings."
- Null Value Handling:
  - When a field value is `[]` (string) or an empty list `[]`, it is exported as an "empty string."
  - If all selected fields in an entire row are empty (None, empty string, `[]` string, empty list), that row will be skipped and not written to the CSV.
- File Encoding: UTF-8 with BOM (`utf-8-sig`).
- Real-time Export Filename: Defaults to `realtime_export.csv`; the path can be customized in the interface input box.

## Local Configuration and Cache

- Configuration File: `config.json`
  - Stores province and city hierarchical data, query status statistics, etc.
  - Data is written to the configuration after being loaded from the remote source; subsequent startups prioritize the local config to speed up loading.
- Manual Reset: You can "Reset Queried Status" in the interface to clear city query markers and statistics.

## FAQ

- Loading failure or slow speed
  - Check if the API Key is valid;
  - The program has built-in retries and rate-limiting; if necessary, please try again a few times or wait a moment.
- Cities in Taiwan Province not displaying
  - The current version automatically fills these if the remote source is empty; please click "Load Province/City" to reload;
  - If they still do not appear, please provide the log information.

## Directory Structure (Brief)

- `main.py`: Main application interface and logic (province/city loading, retrieval, export, etc.)
- `config.json`: Province/city cache and status
- `README.md`: Documentation

## Versions and Update Highlights

- v1.2 (Current)
  - Added: Municipalities are now displayed at the city level; automatic filling for missing data in Taiwan Province.

## Feedback and Support

- If you encounter issues, please submit the reproduction steps, keywords, selected cities, and log screenshots to facilitate fast localization and fixing.
