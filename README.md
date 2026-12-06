# MashboysMD

`mashboysmd.html` is a standalone, client-side song search tool. Open it in a browser, then provide your own CSV or ODS file. The tracker does not connect to Google Sheets.

## Use

1. Open `mashboysmd.html` in a browser.
2. Drop a `.csv` or `.ods` file onto the import area, or select it with the file picker.
3. Search or filter the imported songs by title, artist, album, BPM, key, and other available fields.

The tracker reads CSV files locally and searches all imported songs. Notes can display Markdown links and ODS hyperlink metadata when the file retains it. ODS worksheets are read directly rather than converted to CSV. ODS support loads the SheetJS library from jsDelivr only when an ODS file is imported, so an internet connection is needed for ODS imports; the selected file is not sent to Google Sheets.

## License

MashboysMD is licensed under the Unlicense.
