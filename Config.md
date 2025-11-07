## 🧰 Configuration via environment variables

Environment variables make Kozen Triggers flexible and portable across environments (local dev, CI/CD, containers, or VMs). Define them globally in your system, or load them from an `.env` file using the `--envFile` flag.

Configuration tips:

- Required:
  - `KOZEN_TRIGGER_FILE`: absolute path to your delegate JavaScript file.
  - `KOZEN_TRIGGER_DATABASE`: database name
  - `KOZEN_TRIGGER_COLLECTION`: collection name
  - `KOZEN_TRIGGER_URI`: connection string to the MongoDB server
- Optional:
  - `KOZEN_TRIGGER_KEY` (defaults to `trigger:delegate:default`).
  - `KOZEN_LOG_LEVEL`, `KOZEN_LOG_TYPE` for log verbosity/format.

Example:
```
KOZEN_TRIGGER_DATABASE=test
KOZEN_TRIGGER_COLLECTION=logs
KOZEN_TRIGGER_URI=MDB_URI
KOZEN_TRIGGER_FILE=/home/ec2-user/oto/mytrigger.mjs

KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
KOZEN_MODULE_LOAD=@mongodb-solution-assurance/kozen-trigger

MDB_URI=mongodb://<user>:<pass>@<cluster>:<port>?authMechanism=SCRAM-SHA-256&tls=false&directConnection=true
```

Best practices:

- Keep handlers small and idempotent; handle partial updates and potential retries.
- Use least‑privilege credentials; grant write only if your logic updates documents.
- Avoid heavy I/O inside handlers; offload to queues/background workers if needed.
- Separate delegates per collection/domain for clarity and maintainability.
- Run under a process manager (PM2/systemd) or container orchestration for resilience.

---

← Previous: [Delegate](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Delegate) | Next: [Home](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Home) →

---
