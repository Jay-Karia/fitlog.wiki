This page provides guidelines for contributing to the Fitlog project.

## Getting Started

### Prerequisites

To contribute to Fitlog, you'll need:

- A C compiler (GCC recommended)
- Make build system
- Git version control
- Basic knowledge of C programming
- A GitHub account (for submitting pull requests)

### Setting Up the Development Environment

1. Fork the repository on GitHub
2. Clone your fork locally:

```bash
git clone https://github.com/YOUR-USERNAME/fitlog.git
cd fitlog
```

3. Add the upstream repository as a remote:

```bash
git remote add upstream https://github.com/Jay-Karia/fitlog.git
```

4. Build the project:

```bash
make
```

## Development Workflow

### Creating a New Feature

1. Create a new branch for your feature:

```bash
git checkout -b feature/your-feature-name
```

2. Implement your changes, following the [code style guidelines](#code-style-guidelines)
3. Add tests for your feature (if applicable)
4. Update documentation as needed
5. Commit your changes with descriptive commit messages:

```bash
git commit -m "Add feature: description of your feature"
```

### Bug Fixes

1. Create a new branch for your bug fix:

```bash
git checkout -b fix/bug-description
```

2. Implement your fix
3. Add a test that reproduces the bug (if possible)
4. Commit your changes with a descriptive message:

```bash
git commit -m "Fix: description of the bug and how it was fixed"
```

### Submitting Changes

1. Push your branch to your fork:

```bash
git push origin your-branch-name
```

2. Create a pull request from your fork to the main repository
3. In the pull request description, explain the changes and reference any related issues
4. Wait for review and address any feedback

## Code Style Guidelines

### Formatting

- Use 4 spaces for indentation (no tabs)
- Keep line length under 80 characters when possible
- Use spaces around operators
- Use braces for all control structures, even one-line statements

### Naming Conventions

- Use snake_case for function and variable names
- Use UPPER_CASE for constants and macros
- Prefix function names with component name when appropriate (e.g., `config_get_value`)
- Use clear, descriptive names that indicate purpose

### Function Structure

- Each function should do one thing well
- Keep functions short and focused
- Document function parameters and return values
- Add comments for complex logic

### Error Handling

- Check return values of functions that can fail
- Use consistent error reporting mechanisms
- Clean up resources properly in error cases
- Avoid silent failures

### Memory Management

- Always free dynamically allocated memory
- Check for NULL after malloc/calloc
- Watch for buffer overflows
- Use strncpy instead of strcpy, etc.

## Testing

- Add tests for new functionality
- Ensure existing tests pass with your changes
- Test edge cases and error conditions
- Manual testing of the CLI interface is also important

## Documentation

- Update help text for modified commands
- Update the README.md if necessary
- Add comments to explain complex or non-obvious code
- Document any new configuration options
- Update the wiki documentation

## Pull Request Checklist

Before submitting a pull request, make sure:

- [ ] Code follows the style guidelines
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Code is properly formatted
- [ ] Commit messages are clear and descriptive
- [ ] You've added yourself to CONTRIBUTORS.md (optional)

## Getting Help

If you have questions or need help with contributing:

- Open an issue on GitHub
- Ask in the community discussions
- Contact the maintainers directly

## Code of Conduct

Please note that this project adheres to a [Code of Conduct](./Code-of-Conduct). By participating, you are expected to uphold this code.

---

[Back to Home](./Home) | [Previous: Code Structure](./Code-Structure) | [Next: API Documentation](./API-Docs)

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*

## Code Style Guidelines

### Formatting

- Use 4 spaces for indentation (no tabs)
- Keep line length under 80 characters when possible
- Use spaces around operators
- Use braces for all control structures, even one-line statements

### Naming Conventions

- Use snake_case for function and variable names
- Use UPPER_CASE for constants and macros
- Prefix function names with component name when appropriate (e.g., `config_get_value`)
- Use clear, descriptive names that indicate purpose

### Function Structure

- Each function should do one thing well
- Keep functions short and focused
- Document function parameters and return values
- Add comments for complex logic

### Error Handling

- Check return values of functions that can fail
- Use consistent error reporting mechanisms
- Clean up resources properly in error cases
- Avoid silent failures

### Memory Management

- Always free dynamically allocated memory
- Check for NULL after malloc/calloc
- Watch for buffer overflows
- Use strncpy instead of strcpy, etc.

## Testing

- Add tests for new functionality
- Ensure existing tests pass with your changes
- Test edge cases and error conditions
- Manual testing of the CLI interface is also important

## Documentation

- Update help text for modified commands
- Update the README.md if necessary
- Add comments to explain complex or non-obvious code
- Document any new configuration options
- Update the wiki documentation

## Pull Request Checklist

Before submitting a pull request, make sure:

- [ ] Code follows the style guidelines
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Code is properly formatted
- [ ] Commit messages are clear and descriptive
- [ ] You've added yourself to CONTRIBUTORS.md (optional)

## Getting Help

If you have questions or need help with contributing:

- Open an issue on GitHub
- Ask in the community discussions
- Contact the maintainers directly

## Code of Conduct

Please note that this project adheres to a [Code of Conduct](./Code-of-Conduct). By participating, you are expected to uphold this code.

---

[Back to Home](./Home) | [Previous: Code Structure](./Code-Structure) | [Next: API Documentation](./API-Docs)

*This documentation is part of [Fitlog](https://github.com/Jay-Karia/fitlog) - A lightweight CLI workout tracker*