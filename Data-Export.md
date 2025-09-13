
# Data Export

This page explains how to export and import your workout data with Fitlog.

## Exporting Data

To export all your data to a JSON file:

```bash
fitlog export [filename]
```

If no filename is provided, it will create `fitlog_export.json` in the current directory.

Example:

```bash
fitlog export my_workouts.json
```

## What Gets Exported

The export file includes:

- All exercises
- All workout records
- Configuration settings
- Exercise shortcuts
- ID counter for future entries

## Data Format

The export creates a JSON file with the following structure:

```json
{
  "exercises": [
    {
      "id": "1",
      "name": "Bench Press",
      "shortcut": "bp",
      "description": "",
      "type": "sets"
    },
    // More exercises...
  ],
  "workouts": [
    {
      "id": "1",
      "exercise": "bp",
      "sets": "3",
      "reps": "8",
      "weight": "135",
      "time": "",
      "date": "2025-09-12",
      "notes": ""
    },
    // More workouts...
  ],
  "config": {
    "weight_unit": "kg",
    // More config...
  },
  "shortcuts": {
    // Shortcut mappings...
  },
  "id_counter": 15
}
```

## Importing Data

To import data from a JSON file:

```bash
fitlog import filename.json
```

Example:

```bash
fitlog import my_workouts.json
```

## Use Cases for Import/Export

- Backing up your data
- Transferring data between computers
- Sharing workout routines with others
- Migrating from other fitness tracking apps

## CSV Export

In addition to JSON, you can export your data to CSV format:

```bash
fitlog export --format csv
```

This will create separate CSV files for exercises and workouts in the `.fitlog` directory.

---

[Back to Home](./Home) | [Previous: Logging Workouts](./Logging-Workouts)

---

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*
