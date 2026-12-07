# Code Writing Style

## Function Definition Rules

- In JSDoc, describe every function, each parameter, and the return value.
- In both JavaScript and TypeScript, give each parameter type and the return type in JSDoc. In TypeScript, also use type annotations for each parameter and the return type.
- Start every async function name with `z`, as in `zFunctionName`. Omit this prefix from the filename.
- For an async function returning `Promise<boolean>`, use `zIs{Something}`, such as `zIsReady` in `is_ready.ts`.

## General Rules

- Use module `import` syntax. Import installed packages directly by package name or package subpath in each file that uses them.
- Apply the [division import and export rules](../component.division/concept.md#general-working-model) to local project resources.
- Follow the project's TypeScript and runtime module settings for relative imports and re-exports. For example, use `.js` in a relative path when TypeScript emits a `.js` file and the runtime requires an explicit file extension.
- Group related statements into blocks. Add a comment above each block explaining what it does.
- Leave a blank line between blocks.
- Leave a blank line above every comment. Inside functions, put each comment directly above its code with no blank line in between.
- Follow the [naming rules](./naming_rules.md), including the format for boolean variables.
