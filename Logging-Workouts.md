# Logging Workouts

This page explains how to log your workouts using Fitlog.

## Basic Workout Logging

To log a workout, use the `add` command followed by the exercise shortcut and relevant parameters:

```bash
fitlog add <exercise-shortcut> [options]
```

## Logging Sets-Based Exercises

For exercises that use sets (like bench press, squats, etc.):

```bash
fitlog add bp --sets 3 --reps 8 --weight 135
```

Parameters:

- `--sets` or `-s`: Number of sets
- `--reps` or `-r`: Number of repetitions per set
- `--weight` or `-w`: Weight used (in configured units)

## Logging Time-Based Exercises

For exercises tracked by time (like running, planking, etc.):

```bash
fitlog add run --time 30 --distance 5
```

Parameters:

- `--time` or `-t`: Duration (in configured time unit)
- `--distance` or `-d`: Distance covered (optional)

## Adding Notes

You can add notes to any workout:

```bash
fitlog add bp --sets 3 --reps 8 --weight 135 --notes "Felt strong today"
```

## Specifying Date

By default, workouts are logged for the current date. To log for a different date:

```bash
fitlog add bp --sets 3 --reps 8 --weight 135 --date 2025-09-10
```

## Viewing Logged Workouts

To see your recent workouts:

```bash
fitlog show recent
```

To see all workouts for a specific exercise:

```bash
fitlog show bp
```

## Example Workout Log

Here's an example of a full workout logging session:

```bash
# Log bench press
fitlog add bp --sets 3 --reps 8 --weight 135

# Log squats
fitlog add sq --sets 3 --reps 5 --weight 225

# Log running
fitlog add run --time 20 --notes "Easy pace"
```

---

[Back to Home](./Home) | [Previous: Exercise Management](./Exercise-Management) | [Next: Data Export](./Data-Export)

---

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*
