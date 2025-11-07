## 🚀 Simple Demo: Step by Step

Follow these steps to install, configure, and run Kozen Triggers locally or in your environment.

### 📥 1. Install

Install Kozen in your project.

```shell
npm install @mongodb-solution-assurance/kozen-trigger
```

Check Kozen documentation in CLI mode

```shell
npx kozen --action=help
```

Check Trigger Tool documentation within Kozen

```shell
npx kozen --action=trigger:help
```

### 🤖 2. Create the delegate

Create a trigger delegate file exporting handlers. Kozen calls the operation-specific handler (e.g., `update`) and then the catch‑all (`default`), if present.

FILE: `/home/user/mytrigger.js`

```js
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

For better understanding, please read the ['Delegate' section](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Delegate)

**Note:** Your trigger file only needs to export the functions for the operations you want to handle (e.g., `insert`, `update`, `delete`, `replace`, etc.). The example shows a `default` handler to capture all events, while `update` is invoked only when `change.operationType === 'update'`. By naming your exports to match MongoDB operation types, you get native filtering without writing a switch‑case or multiple conditionals in a single global handler.

### 📝 3. Create the env file

Provide connection details and the path to your delegate file.

FILE: `/home/user/.env`

```env
KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
KOZEN_MODULE_LOAD=@mongodb-solution-assurance/kozen-trigger

KOZEN_TRIGGER_FILE=/home/user/mytrigger.js
KOZEN_TRIGGER_DATABASE=test
KOZEN_TRIGGER_COLLECTION=logs
KOZEN_TRIGGER_URI=mongodb+srv://user:pass@cluster0.mongodb.net/test?retryWrites=true&w=majority&appName=Cluster0
```

**Note:** This file is a convenient way to load local environment variables for Kozen without modifying your system configuration. If you prefer, you can define the same variables at the operating system level, and this file will not be required.

For better understanding, please read the ['Config' section](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Config)

### 🧑‍💻 4. Start the service

Start Kozen with your environment file. This launches the change stream watcher.

```shell
npx kozen --action=trigger:start --envFile=/home/user/.env
```

**Note:** Include the parameter `--envFile=/home/user/.env` only if you want to load local environment variables. If all variables are already set in the global environment, this option is not required.

### 🔍 5. Observe logs

Confirm startup and see event logs when changes occur in the target collection.

```
{
  flow: '2025102011354943',
  message: 'Trigger as service started',
  data: { database: 'test', collection: 'logs' },
  level: 'INFO',
  date: '2025-10-20T09:35:49.982Z'
}
{
  flow: 'K2025102011354733-DEV',
  src: 'bin:Kozen',
  data: {
    params: {
      action: 'start',
      envFile: '/home/user/.env',
      stack: 'DEV',
      project: 'K2025102011354733',
      type: 'cli',
      module: 'trigger:controller:cli'
    }
  },
  category: 'cli:tool',
  level: 'INFO',
  date: '2025-10-20T09:35:49.983Z'
}
{
  flow: '2025102011360093',
  message: 'Change detected:',
  data: {
    ns: { db: 'test', coll: 'logs' },
    operationType: 'update',
    documentKey: { _id: new ObjectId('68ee5fa8731b780c175fdbef') },
    updatedFields: { des: 'Ttest5', name: 'TdeTmo' },
    removedFields: [],
    truncatedArrays: []
  },
  level: 'INFO',
  date: '2025-10-20T09:36:00.431Z'
}
{
  flow: '2025102011360041',
  message: 'Updated document',
  data: {
    _id: new ObjectId('68ee5fa8731b780c175fdbef'),
    des: 'Ttest5',
    name: 'TdeTmo',
    extraField: 'Added by Kozen Trigger'
  },
  level: 'INFO',
  date: '2025-10-20T09:36:00.664Z'
}
{
  flow: '2025102011360055',
  message: 'Global change detected:',
  data: {
    operationType: 'update',
    database: 'test',
    collection: 'logs',
    documentKey: { _id: new ObjectId('68ee5fa8731b780c175fdbef') }
  },
  level: 'INFO',
  date: '2025-10-20T09:36:00.666Z'
}
```

**Note:** These logs are produced by the native logger available as `tools.assistant.logger`, which is passed into your handlers via the `tools` parameter. The output format and verbosity are controlled by the environment variables `KOZEN_LOG_LEVEL` and `KOZEN_LOG_TYPE`; you can adjust them to other supported options as needed. Using this logger is optional you can substitute `console.log` however, the recommended approach is to use Kozen’s native logger because it is optimized for structured output, correlation via `flow`, and common operational use cases.

---

← Previous: [Home](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Home) | Next: [Delegate](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Delegate) →

---