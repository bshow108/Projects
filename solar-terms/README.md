# Solar Terms (24 Jieqi) Calendar Generator

Generate ICS calendar files for Chinese Solar Terms compatible with iOS, Android, and Windows calendar applications.

## Overview

The Solar Terms (节气 - Jieqi) are 24 points in the traditional Chinese lunisolar calendar, dividing the year into 24 equal parts of approximately 15 days each. This tool converts Solar Terms data into standard ICS (iCalendar) format that can be imported into any calendar application.

## Features

- ✅ Supports iOS Calendar, Android Calendar, Outlook, and Windows Calendar
- ✅ Bilingual events (English and Chinese names)
- ✅ Automatic 30-minute reminders
- ✅ Proper timezone handling
- ✅ Accurate event times from astronomical calculations
- ✅ Easy to use Python script

## Quick Start

### Prerequisites

- Python 3.6+
- CSV data file with Solar Terms dates and times

### Installation

1. Clone or download this project
2. Place your CSV file in the same directory as the script
3. Run the script:

```bash
python generate_solar_terms_ics.py
```

### Output

The script generates `solar_terms.ics` file that can be imported into any calendar application.

## CSV File Format

The input CSV must have the following columns:

```csv
Solar Term,Date,Time
Minor Cold 小寒,5/1/2026,16:19:01
Major Cold 大寒,20/1/2026,9:41:29
...
```

- **Solar Term**: Name in English and Chinese (e.g., "Minor Cold 小寒")
- **Date**: Format D/M/YYYY or DD/M/YYYY (e.g., 5/1/2026 or 05/01/2026)
- **Time**: Format HH:MM:SS in 24-hour format

## How to Import

### iOS
1. Email yourself the `solar_terms.ics` file
2. Open the email on your iPhone
3. Tap the attachment
4. Tap "Add All" to import to Calendar
5. Or use AirDrop with Calendar app

### Android
1. Email yourself the `solar_terms.ics` file
2. Open the email on your Android device
3. Download the attachment
4. Select Calendar app to open it
5. Or use Google Calendar's import feature

### Windows
1. Double-click the `solar_terms.ics` file
2. Select Outlook or Windows Calendar to open
3. Or drag and drop into Calendar app

### macOS
1. Double-click the `solar_terms.ics` file
2. Calendar app will open and ask to import
3. Click "Add" to confirm

## Solar Terms List

| # | English | Chinese | Approximate Date |
|---|---------|---------|------------------|
| 1 | Minor Cold | 小寒 | Jan 5-6 |
| 2 | Major Cold | 大寒 | Jan 20-21 |
| 3 | Start of Spring | 立春 | Feb 3-4 |
| 4 | Rain Water | 雨水 | Feb 18-19 |
| 5 | Awakening of Insects | 惊蛰 | Mar 5-6 |
| 6 | Spring Equinox | 春分 | Mar 20-21 |
| 7 | Clear and Bright | 清明 | Apr 4-5 |
| 8 | Grain Rain | 谷雨 | Apr 19-20 |
| 9 | Start of Summer | 立夏 | May 5-6 |
| 10 | Grain Buds | 小满 | May 20-21 |
| 11 | Grain in Ear | 芒种 | Jun 5-6 |
| 12 | Summer Solstice | 夏至 | Jun 20-21 |
| 13 | Minor Heat | 小暑 | Jul 6-7 |
| 14 | Major Heat | 大暑 | Jul 22-23 |
| 15 | Start of Autumn | 立秋 | Aug 7-8 |
| 16 | End of Heat | 处暑 | Aug 22-23 |
| 17 | White Dew | 白露 | Sep 7-8 |
| 18 | Autumn Equinox | 秋分 | Sep 22-23 |
| 19 | Cold Dew | 寒露 | Oct 8-9 |
| 20 | Frost's Descent | 霜降 | Oct 23-24 |
| 21 | Start of Winter | 立冬 | Nov 7-8 |
| 22 | Minor Snow | 小雪 | Nov 22-23 |
| 23 | Major Snow | 大雪 | Dec 6-7 |
| 24 | Winter Solstice | 冬至 | Dec 21-22 |

## Configuration

Edit the script to customize:

```python
csv_input = "solar_terms_data.csv"  # Your CSV filename
ics_output = "solar_terms.ics"       # Output filename
```

## Script Features

- **Flexible Date Parsing**: Handles various date formats (D/M/YYYY, DD/MM/YYYY, etc.)
- **Name Extraction**: Automatically separates English and Chinese names
- **Event Duration**: Sets 1-hour duration for each event
- **Reminders**: Adds 30-minute reminders to each event
- **Unique IDs**: Generates unique identifiers for each event
- **Error Handling**: Skips invalid entries and reports errors

## Requirements

- Python 3.6+
- Standard library only (csv, datetime, re, pathlib)
- No external dependencies needed!

## Notes

- Times are in local timezone format in the ICS file
- Each event is set to 1 hour duration for better visibility
- 30-minute reminders are included for all events
- Events are marked as CONFIRMED status
- Compatible with CalDAV servers for syncing

## License

Feel free to use and modify for personal use.

## Support

For issues or questions:
1. Check the CSV file format is correct
2. Ensure Python 3.6+ is installed
3. Verify dates are in D/M/YYYY format
4. Check that your calendar app supports ICS import

## Data Source

Solar Terms data includes accurate astronomical times for years 2026-2030. Additional years can be added to the CSV file.

---

**Last Updated**: 2026  
**Data Range**: 2026-2030
