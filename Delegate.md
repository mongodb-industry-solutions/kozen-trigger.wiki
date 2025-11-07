## 🧠 Delegate Overview

Delegates are the controllers that Kozen binds to MongoDB Change Streams. Each delegate is a JavaScript module where every exported function maps to a database event. Kozen invokes those functions for you, injecting the change document and a toolkit so you can focus on business logic instead of plumbing.

With a delegate you can enrich documents, enforce custom validation, call external services, coordinate multi-collection workflows, or orchestrate downstream systems without leaving MongoDB. Because the delegate is just code, you can version it, test it, and ship it alongside the rest of your application.

## 🛠️ Event Handlers

Kozen matches exported function names with MongoDB Change Stream `operationType` values. Implement only the handlers you need:
- `insert`, `update`, `replace`, `delete`
- `invalidate`
- Metadata events if enabled on your deployment: `drop`, `rename`, `dropDatabase`, `createIndexes`, `dropIndexes`, `modify`, `shardCollection`, `refineCollectionShardKey`, and more.

Catch-all options let you run shared logic:
- `default(change, tools)` runs after the specific handler.
- `on(change, tools)` is an alias if you prefer a more semantic name.

You can also expose friendly aliases such as `create` → `insert`, `modify` → `update`, or `remove` → `delete` inside your delegate to communicate intent to teammates.

### Example: minimal ESM delegate

```js
export async function insert(change, tools) {
  const { assistant, dbName, collectionName } = tools;

  assistant?.logger?.info({
    flow: tools.flow,
    message: "Document inserted",
    data: {
      database: dbName,
      collection: collectionName,
      document: change.fullDocument,
    },
  });
}

export default function on(change, tools) {
  tools.assistant?.logger?.debug({
    flow: tools.flow,
    message: `Handled ${change.operationType}`,
  });
}
```

## 🧾 Handler Inputs

Every handler receives two parameters that stay consistent across events:
- `change`: the MongoDB Change Stream document describing what happened. It contains `operationType`, namespace information (`ns.db`, `ns.coll`), `documentKey`, and for updates the `updateDescription` (`updatedFields`, `removedFields`, `truncatedArrays`).
- `tools`: helpers provided by Kozen so your handler can log, trace, and interact with MongoDB without manual setup.

```ts
// Tools your handler receives from Kozen
export interface ITriggerTools {
    assistant?: IIoC;                // Includes assistant.logger for structured logs
    flow?: string;                   // Correlation ID for tracing a single event
    changeStream?: ChangeStream;     // Underlying change stream (rarely needed)
    collectionName?: string;         // Target collection name
    collection?: Collection;         // Ready-to-use MongoDB collection handle
    dbName?: string;                 // Target database name
    db?: Db;                         // Ready-to-use MongoDB db handle
}
```

Kozen resolves the right handler with these rules:
- It calls the operation-specific export (`insert`, `update`, and so on) when present.
- It then runs `default` or `on` for shared logic.
- Missing handlers are skipped gracefully, and runtime errors are captured so the stream keeps running.

## 🔧 Power of Kozen Tools

The `tools` parameter is what makes delegates powerful. It exposes the Kozen Inversion of Control (IoC) container through `assistant`, giving you native dependency injection and access to every module you configured Kozen to load. That means:
- You can resolve shared services (HTTP clients, queues, analytics, custom SDKs) from the container instead of hand-writing imports.
- Kozen keeps module instantiation consistent, avoiding circular dependencies and reducing cold-start times.
- Logging, tracing, and configuration share the same context (`flow`, `assistant.logger`, typed settings), so handlers stay small and testable.

In practice, a delegate can call other Kozen modules, schedule jobs, or reuse domain services without worrying about relative paths or Node resolution edge cases. The container also caches dependencies, which improves runtime performance compared with re-importing libraries in every handler.

## 🧩 Module Systems Simplified

Node.js supports two module systems:
- **CommonJS (CJS)** uses `require()` and `module.exports`. It loads modules synchronously and has been the default for Node since the beginning.
- **ECMAScript Modules (ESM)** use `import`/`export`, enable top-level `await`, and enforce static dependency graphs. Files typically end with `.mjs`, or you enable them via `"type": "module"` in `package.json`.

### How Kozen loads delegates

Kozen follows Node's conventions so it can load either format transparently:

1. If your delegate path ends with `.mjs`, Kozen treats it as ESM. If it ends with `.cjs`, it treats it as CommonJS.
2. When the file ends with `.js`, Kozen walks up the directory tree to find the nearest `package.json` and inspects its `type` property. Supported values are `"module"` (ESM) and `"commonjs"` (CJS). If the property is missing, Node defaults to CommonJS.
3. Local installations typically have `package.json` available, while global installations might not. In those cases Kozen falls back to Node's default unless you override it.
4. You can override detection explicitly with the environment variable `KOZEN_TRIGGER_DELEGATE_TYPE=commonjs` (or from the CLI `--delegateType=commonjs`). Accepted values are `esm`, `mjs`, `module`, `commonjs`, and `cjs`. Kozen groups `commonjs` and `cjs` as CommonJS, and treats the rest as ESM.

This logic gives you the flexibility to ship delegates as `.mjs`, `.cjs`, plain `.js` with a matching `package.json`, or even override the mode per deployment without refactoring your code.

### CommonJS example

Use this pattern when your delegate lives in a CommonJS project (for example, legacy Node.js apps or tooling that still relies on `require`).

```js
async function insert(change, tools) {
  const { assistant, dbName, collectionName } = tools;

  assistant?.logger?.info({
    flow: tools.flow,
    message: "Document inserted",
    data: {
      database: dbName,
      collection: collectionName,
      document: change.fullDocument,
    },
  });
}

function handleAny(change, tools) {
  tools.assistant?.logger?.debug({
    flow: tools.flow,
    message: `Handled ${change.operationType}`,
  });
}

module.exports = {
  insert,
  on: handleAny,
};
```

### ESM example

Reach for this variant when your project already opts into ESM through `.mjs` files or `"type": "module"`; it mirrors the CommonJS logic but with native `import`/`export` semantics.

```js
export async function insert(change, tools) {
  const { assistant, dbName, collectionName } = tools;

  assistant?.logger?.info({
    flow: tools.flow,
    message: "Document inserted",
    data: {
      database: dbName,
      collection: collectionName,
      document: change.fullDocument,
    },
  });
}

export default function handleAny(change, tools) {
  tools.assistant?.logger?.debug({
    flow: tools.flow,
    message: `Handled ${change.operationType}`,
  });
}
```

### Package configuration example

When you keep your delegate alongside application code, a minimal `package.json` describing the module type is often the cleanest solution. Kozen reads this metadata and loads the file with the right semantics nothing else is required. 

**File**: `package.json`
```json
{
  "type": "module",
  "dependencies": {
    "@mongodb-solution-assurance/kozen-trigger": "^1.0.3"
  }
}
```

Bear in mind that traversing directories to find the nearest `package.json` has a cost: it is acceptable for a single file, but at scale or when startup latency matters, rely on the alternatives above (explicit extensions, the `KOZEN_TRIGGER_DELEGATE_TYPE` variable, or the `--delegateType` CLI flag).


---

← Previous: [Get Started](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Get-Started) | Next: [Config](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Config) →

---
