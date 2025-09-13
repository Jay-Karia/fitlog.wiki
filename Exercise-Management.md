# Exercise Management

This page explains how to create, list, and manage exercises in Fitlog.

## Exercise Types

Fitlog supports different types of exercises:

- **Sets-based exercises**: Traditional strength exercises like bench press or squats
- **Time-based exercises**: Endurance exercises like running or planks

## Creating Exercises

To create a new exercise:

```bash
fitlog create "Exercise Name" shortcut [type]
```

Where:

- `Exercise Name` is the full name of the exercise
- `shortcut` is a short code for quick reference
- `type` (optional) is either `sets` (default) or `time`

Examples:

```bash
# Create a sets-based exercise
fitlog create "Bench Press" bp sets

# Create a time-based exercise
fitlog create "Treadmill" tm time
```

## Listing Exercises

To see all your exercises:

```bash
fitlog list
```

This will show a table with all exercises, their shortcuts, and types.

## Removing Exercises

To remove an exercise:

```bash
fitlog remove exercise <shortcut>
```

Example:

```bash
fitlog remove exercise bp
```

## Exercise Properties

Each exercise has the following properties:

- **ID**: Unique identifier
- **Name**: Full name of the exercise
- **Shortcut**: Short code for quick reference
- **Description**: Optional description
- **Type**: Either `sets` or `time`

## Best Practices

- Use meaningful names for exercises
- Choose intuitive shortcuts (2-3 letters)
- Group similar exercises with similar shortcuts (e.g., `bp` for bench press, `ibp` for incline bench press)
- Use descriptions to specify equipment or form notes

---

[Back to Home](./Home) | [Previous: Configuration](./Configuration) | [Next: Logging Workouts](./Logging-Workouts)

---

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*
