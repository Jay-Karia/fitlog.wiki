# Configuration

This page explains how to configure Fitlog to suit your preferences.

## Configuration File

Fitlog stores its configuration in a file located at `.fitlog/config.ini`. You can edit this file directly or use the `config` commands.

## Available Configuration Options

| Option | Description | Default | Possible Values |
|--------|-------------|---------|----------------|
| `weight_unit` | Unit for weight | `kg` | `kg`, `lb` |
| `date_format` | Format for dates | `YYYY-MM-DD` | Any valid date format |
| `time_format` | Format for time | `HH:MM` | Any valid time format |
| `decimal_places` | Decimal places for weights | `1` | Any integer |
| `recent_count` | Number of recent workouts to show | `5` | Any integer |
| `time_unit` | Unit for time-based exercises | `s` | `s` (seconds), `m` (minutes) |

## Setting Configuration Values

You can set configuration values using the `config set` command:

```bash
fitlog config set weight_unit lb
```

## Getting Configuration Values

To view a specific configuration value:

```bash
fitlog config get weight_unit
```

## Listing All Configuration Values

To see all current configuration values:

```bash
fitlog config list
```

## Reset to Default Configuration

To reset all configuration values to their defaults:

```bash
fitlog config reset
```

## Example Configuration File

```ini
weight_unit=kg
date_format=YYYY-MM-DD
time_format=HH:MM
decimal_places=1
recent_count=5
time_unit=s
```

---

[Back to Home](./Home) | [Previous: Commands Reference](./Commands) | [Next: Exercise Management](./Exercise-Management)

---

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*
