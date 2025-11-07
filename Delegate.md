## 🧠 What is a Delegate?

A delegate is a small controller module that implements functions which Kozen connects to MongoDB Change Stream events. Each handler is invoked when the corresponding event happens, with the change document and a set of helpful tools.

## ⚙️ Supported handlers

Handler names match MongoDB Change Stream `operationType` values. Implement only what you need:
- `insert`, `update`, `replace`, `delete`
- `invalidate`
- Collection/DB metadata events (if enabled): `drop`, `rename`, `dropDatabase`, `createIndexes`, `dropIndexes`, `modify`, `shardCollection`, `refineCollectionShardKey`, etc.

Catch‑all options:
- `default(change, tools)` — called after the operation‑specific handler (if present)
- `on(change, tools)` — alternative catch‑all signature

Notes:
- There is no "read" event in Change Streams. For CRUD‑style readability, you may add thin wrappers like `create` → `insert`, `modify` → `update`, `remove` → `delete` within your own delegate.

### Parameters your handlers receive:
- change: A MongoDB Change Stream document describing what happened.
  - Common fields:
    - `operationType`: 'insert' | 'update' | 'delete' | 'replace' | ...
    - `ns`: `{ db, coll }` (namespace)
    - `documentKey`: identifier of the affected document (e.g., `{ _id: ... }`)
    - For updates: `updateDescription` including `updatedFields`, `removedFields`, `truncatedArrays`
- tools: Runtime helpers provided by Kozen so your handler can log and interact with the database safely and consistently.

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

How handler resolution works:
- Kozen finds an operation‑specific function by name from your delegate (e.g., `insert`, `update`, `delete`, `replace`).
- Kozen also calls a catch‑all handler if present: `on` or `default`.
- If no appropriate handler exists, Kozen logs a warning and skips the event.
- Errors in handlers are caught and logged; the stream continues running.


## 🧩 CommonJS vs ESM: how Kozen resolves delegates

Kozen supports both module systems transparently:
- Projects with `package.json` `{ "type": "module" }` are treated as ESM and loaded via dynamic `import()`.
- Otherwise, Kozen uses `require()` (CommonJS).
- Named exports are matched by event name (`insert`, `update`, ...). If a default export exists, it is treated as a catch‑all (`default`).

This means you can author delegates in either syntax without extra configuration.

CommonJS format

```js
/**
 * Catch: Update Event
 */
async function update(change, tools) {
  const { collection, assistant, flow } = tools;

  // Log the change event using the tools' logger if available
  assistant?.logger?.info({
    flow,
    message: "Change detected:",
    data: {
      ns: change.ns,
      operationType: change.operationType,
      documentKey: change.documentKey,
      updatedFields: change?.updateDescription?.updatedFields,
      removedFields: change?.updateDescription?.removedFields,
      truncatedArrays: change?.updateDescription?.truncatedArrays,
    },
  });

  // Fetch the updated full document
  const updatedDoc = await collection.findOne(change.documentKey);

  // Add extra fields or validate the data
  if (updatedDoc) {
    // Example of adding a new field
    updatedDoc.extraField = "Added by Kozen Trigger";

    // Update the collection with the new fields
    await collection.updateOne(change.documentKey, { $set: updatedDoc });
  }

  // Log the updated document using the tool's logger if available
  assistant?.logger?.info({
    flow,
    message: "Updated document",
    data: updatedDoc,
  });
}

/**
 * Catch: All Events
 */
function handleChange(change, tools) {
  tools.assistant?.logger?.info({
    flow: tools.flow,
    message: "Global change detected:",
    data: {
      operationType: change.operationType,
      database: tools.dbName,
      collection: tools.collectionName,
      documentKey: change.documentKey,
    },
  });
}

// Export the functions using CommonJS syntax
module.exports = {
  update,
  handleChange,
};
```


ESM standard
```js
/**
 * Catch: Update Event
 */
export async function update(change, tools) {
  const { collection, assistant, flow } = tools;

  // Log the change event using the tools' logger if available
  assistant?.logger?.info({
    flow,
    message: "Change detected:",
    data: {
      ns: change.ns,
      operationType: change.operationType,
      documentKey: change.documentKey,
      updatedFields: change?.updateDescription?.updatedFields,
      removedFields: change?.updateDescription?.removedFields,
      truncatedArrays: change?.updateDescription?.truncatedArrays,
    },
  });

  // Fetch the updated full document
  const updatedDoc = await collection.findOne(change.documentKey);

  // Add extra fields or validate the data
  if (updatedDoc) {
    // Example of adding a new field
    updatedDoc.extraField = "Added by Kozen Trigger";

    // Update the collection with the new fields
    await collection.updateOne(change.documentKey, { $set: updatedDoc });
  }

  // Log the updated document using the tool's logger if available
  assistant?.logger?.info({
    flow,
    message: "Updated document",
    data: updatedDoc,
  });
}

/**
 * Catch: All Events
 */
export default function (change, tools) {
  tools.assistant?.logger?.info({
    flow: tools.flow,
    message: "Global change detected:",
    data: {
      operationType: change.operationType,
      database: tools.dbName,
      collection: tools.collectionName,
      documentKey: change.documentKey,
    },
  });
}
```


File: package.json
```json
{
  "type": "module",
  "dependencies": {
    "@mongodb-solution-assurance/kozen-trigger": "^1.0.3"
  }
}
```

---

← Previous: [Get Started](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Get-Started) | Next: [Config](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Config) →

---