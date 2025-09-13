# Quick Start

This page will help you get started with Fitlog quickly.

## Initialize Fitlog

After installation, you need to initialize Fitlog:

```bash
fitlog init
```

This will create a `.fitlog` directory in your home folder to store your workout data.

## Create Your First Exercise

To add your first exercise:

```bash
fitlog create "Bench Press" bp
```

This creates an exercise named "Bench Press" with the shortcut "bp".

## Log Your First Workout

Now you can log your workout:

```bash
fitlog add bp --sets 3 --reps 10 --weight 5
```

## View Your Progress

To view your recent workouts:

```bash
fitlog show log --last 5
```

## Next Steps

Now that you've gotten started, you can:

- Create more exercises
- Log different types of workouts
- Explore the configuration options
- Export your data for backup

Check out the [Commands Reference](./Commands) for a complete list of available commands.

---

[Back to Home](./Home) | [Previous: Installation](./Installation) | [Next: Commands Reference](./Commands)
