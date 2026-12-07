# General Naming Rules

Component-specific rules or a specially defined rule can override these defaults.

- Use `snake_case` for files and directories. Use `PascalCase` for a file whose main purpose is to hold one class.
- Reserve `ALL_UPPER_CASE` for values designated as constants, such as `MAX_RETRIES`. Name other `const` bindings by their role using the rules below.
- Use `camelCase` for variables. Use `is{Something}` for boolean variables, such as `isReady`.
- Name mapping objects in `camelCase` using `{something}To{Something}`, such as `statusToLabel`.
- Use `camelCase` for functions. For functions that return a boolean, use `is{Something}`, such as `isValid`. For async functions, follow the [async function naming rule](./code_writing_style.md#function-definition-rules).
- Use `PascalCase` for classes.
