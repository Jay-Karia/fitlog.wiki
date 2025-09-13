# Welcome to Fitlog Documentation 📋

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-0.0.2-blue.svg)](https://github.com/Jay-Karia/fitlog/releases)

CLI Workout logger

## Getting Started

To start using Fitlog, check out our [Installation Guide](./Installation.md) and the [Quick Start](./Quick-Start.md) page.

```bash
# Quick installation
git clone https://github.com/Jay-Karia/fitlog.git
cd fitlog
make

# Initialize fitlog
./dist/fitlog init

# Create your first exercise
./dist/fitlog create "Bench Press" bp

# Log your exercise
./dist/fitlog add bp --sets 3 --reps 8 --weight 5
```

**Note**: You can add the output directory (`./dist`) to your system's PATH variable for easier access to the `fitlog` command. OR use the installer from the [releases page](https://github.com/Jay-Karia/fitlog/releases).

## Documentation

- [Installation Guide](./Installation.md) - Set up Fitlog on your system
- [Quick Start](./Quick-Start.md) - Get up and running quickly
- [Commands Reference](./Commands.md) - Complete list of available commands
- [Configuration](./Configuration.md) - Customize Fitlog settings
- [Exercise Management](./Exercise-Management.md) - Create and manage exercises
- [Logging Workouts](./Logging-Workouts.md) - Track your fitness progress
- [Data Export](./Data-Export.md) - Export your workout data

## Release Information

### Latest Version: 0.0.2

- Added support for configuration management using the `config` command
- Export the fitlog data into a single JSON file using `export` command
- Import a JSON file to update the currect fitlog database using `import` command

[Download Releases](https://github.com/Jay-Karia/fitlog/releases)

## Contributing

Please see our [Contributing Guide](./Contributing.md) for detailed information on how to contribute to Fitlog.
