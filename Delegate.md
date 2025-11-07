Parameters passed to your handlers:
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


CommunJs format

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