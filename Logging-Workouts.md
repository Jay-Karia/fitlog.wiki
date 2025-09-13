# Logging Workouts

This page explains how to log your workouts using Fitlog.

## Basic Workout Logging

To log a workout, use the `add` command followed by the exercise shortcut and relevant parameters:

```bash
fitlog add <exercise> [options]
```

## Logging Sets-Based Exercises

For exercises that use sets (like bench press, bicep curl, etc.):

```bash
fitlog add bp --sets 3 --reps 8 --weight 135
```

Parameters:

- `--sets`: Number of sets
- `--reps`: Number of repetitions per set
- `--weight`: Weight used (in configured units)

## Logging Time-Based Exercises

For exercises tracked by time (like running, planking, etc.):

```bash
fitlog add dh --sets 3 --time 30
```

Parameters:

- `--time` or `-t`: Duration (in configured time unit)

## Logging Bodyweight Exercises

For bodyweight exercises (like push-ups, pull-ups, etc.):

```bash
fitlog add pu --sets 4 --reps 15
```

Parameters:

- `--sets`: Number of sets
- `--reps`: Number of repetitions per set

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

**Note**: The date should be in configured format.

## Viewing Logged Workouts

To see your recent workouts:

```bash
fitlog show log --last 5
```

## Example Workout Log

Here's an example of a full workout logging session:

```bash
# Log bench press
fitlog add bp --sets 3 --reps 8 --weight 135

# Log squats
fitlog add sq --sets 3 --reps 5 --weight 225

# Log dead hanging
fitlog add dh --sets 3 --time 20
```

---

[Back to Home](./Home) | [Previous: Exercise Management](./Exercise-Management) | [Next: Data Export](./Data-Export)
