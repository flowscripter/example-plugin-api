# example-plugin-api

[![version](https://raw.githubusercontent.com/flowscripter/example-plugin-api/badges/version.svg)](https://github.com/flowscripter/example-plugin-api/releases)
[![build](https://github.com/flowscripter/example-plugin-api/actions/workflows/release-bun-library.yml/badge.svg?branch=main)](https://github.com/flowscripter/example-plugin-api/actions/workflows/release-bun-library.yml?query=branch%3Amain+is%3Asuccess)
[![coverage](https://raw.githubusercontent.com/flowscripter/example-plugin-api/badges/coverage.svg)](https://github.com/flowscripter/example-plugin-api/blob/badges/coverage.md)
[![docs](https://raw.githubusercontent.com/flowscripter/example-plugin-api/badges/docs.svg)](https://flowscripter.github.io/example-plugin-api/index.html)
[![license](https://raw.githubusercontent.com/flowscripter/example-plugin-api/badges/license.svg)](https://github.com/flowscripter/example-plugin-api/blob/main/LICENSE)

> Example plugin API for
> [dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)

## Bun Module Usage

Add the module:

`bun add @flowscripter/example-plugin-api`

Use the module:

```typescript
import {
  EXTENSION_POINT_1,
  ExtensionPoint1,
} from "@flowscripter/example-plugin-api";

// ExtensionPoint1 is identified by EXTENSION_POINT_1 identifier

class MyExtensionPointImplementation implements ExtensionPoint1 {
  public sayHello(): void {
    // greetings...
  }
}
```

## Development

Build (produces `dist/` for Node.js and TypeScript consumers; Bun uses raw source directly):

`bun run build`

Test:

`bun test`

Format:

`bun fmt`

Format check:

`bun fmt --check`

Lint (warnings fail the check):

`bun lint --max-warnings=0 index.ts`

Formatting and linting use Bun's built-in `bun fmt` and `bun lint` with their default style and rules. Lint warnings fail the check, as they do in CI.

Generate HTML API Documentation:

`bunx typedoc index.ts`

## Documentation

### Overview

```mermaid
classDiagram

   class ExtensionPoint1 {
      <<interface>>
      sayHello()
   }
```

### Framework API

Refer to the
[dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)
for an overview of what this example is demonstrating.

### API

Link to auto-generated API docs:

[API Documentation](https://flowscripter.github.io/example-plugin-api/index.html)

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter
