Configuration tips:

- Required:
  - `KOZEN_TRIGGER_FILE`: absolute path to your delegate JavaScript file.
  - `KOZEN_TRIGGER_DATABASE`: database name
  - `KOZEN_TRIGGER_COLLECTION`: collection name
  - `KOZEN_TRIGGER_URI`: connection string to the MongoDB server
- Optional:
  - `KOZEN_TRIGGER_KEY` (defaults to `trigger:delegate:default`).
  - `KOZEN_LOG_LEVEL`, `KOZEN_LOG_TYPE` for log verbosity/format.

Best practices:

- Keep handlers small and idempotent; handle partial updates and potential retries.
- Use least‑privilege credentials; grant write only if your logic updates documents.
- Avoid heavy I/O inside handlers; offload to queues/background workers if needed.
- Separate delegates per collection/domain for clarity and maintainability.
- Run under a process manager (PM2/systemd) or container orchestration for resilience.
