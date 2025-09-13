# Commands Reference

This page provides a comprehensive reference for all Fitlog commands.

## General Commands

| Command | Description | Example |
|---------|-------------|---------|
| `init` | Initialize Fitlog | `fitlog init` |
| `--help` | Show help information | `fitlog --help` |
| `--version` | Show version information | `fitlog --version` |

## Exercise Management

| Command | Description | Example |
|---------|-------------|---------|
| `create` | Create a new exercise | `fitlog create "Bench Press" bp` |
| `list` | List all exercises | `fitlog list` |
| `remove exercise` | Remove an exercise | `fitlog remove exercise bp` |

## Workout Logging

| Command | Description | Example |
|---------|-------------|---------|
| `add` | Add a workout | `fitlog add bp --sets 3 --reps 8 --weight 135` |
| `show recent` | Show recent workouts | `fitlog show recent` |
| `show stats` | Show workout statistics | `fitlog show stats bp` |

## Data Management

| Command | Description | Example |
|---------|-------------|---------|
| `export` | Export data to JSON | `fitlog export data.json` |
| `import` | Import data from JSON | `fitlog import data.json` |

## Configuration

| Command | Description | Example |
|---------|-------------|---------|
| `config set` | Set a configuration value | `fitlog config set weight_unit kg` |
| `config get` | Get a configuration value | `fitlog config get weight_unit` |
| `config list` | List all configuration values | `fitlog config list` |

## Advanced Options

Each command supports additional options. Use `fitlog <command> --help` to see command-specific help.

---

[Back to Home](./Home) | [Previous: Quick Start](./Quick-Start) | [Next: Configuration](./Configuration)

---

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*
