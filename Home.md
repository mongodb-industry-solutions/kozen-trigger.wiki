In Kozen, the modules are used as independent tools. The Triggers module becomes a solution designed to provide support for Self-Hosted Triggers in a simple way, whether you're using MongoDB Atlas, Enterprise Advanced, or Community Edition. This helps streamline the process of managing triggers across different MongoDB deployments.

## 📚 Self‑Hosted Triggers

Kozen can run MongoDB Change Stream based triggers on your own infrastructure. If you’ve used MongoDB Atlas Triggers, think of this as a self‑hosted alternative: you write a small JavaScript file (the delegate) that exports simple functions per operation, and Kozen wires everything up to stream change events into your code.

## 🎯 Overview

Atlas context: MongoDB Atlas provides a fully managed Triggers service. Kozen offers a similar capability you can run anywhere (local, on‑premises, cloud), while keeping your logic in a single, easy‑to‑maintain JS file.

Basic → Advanced overview:
- Basic: install Kozen, point to your `.env`, and use the example [Delegate](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Delegate).
- Intermediate: learn how Kozen routes events and how to configure environment variables safely.
- Advanced: adopt best practices for idempotency, security, performance, and operations.

## 🚀 Quick checklist:
- Install Kozen.
- Write the delegate with `insert`/`update`/`delete`/`replace` and optional `on`/`default`.
- Fill `.env` with `KOZEN_TRIGGER_*` settings.
- Start the service and verify logs.

For better understanding, please read the ['Get Started' section](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Get-Started)

## 🧭 Where to go next
- Get going fast: [Get Started](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Get-Started)
- Learn how handlers work: [Delegate](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Delegate)
- Configure everything via env vars: [Config](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Config)

## 📖 References
- [Kozen Triggers through DeepWiki](https://deepwiki.com/mongodb-industry-solutions/kozen-trigger/1-overview)
- [Disclaimer and Usage Policy](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/POLICY)
- [How to Contribute to Kozen Ecosystem](https://github.com/mongodb-industry-solutions/kozen-engine/wiki/Contribute)
- [Official Kozen Documentation](https://github.com/mongodb-industry-solutions/kozen-engine/wiki)
- [What are Database Triggers?](https://www.mongodb.com/resources/products/capabilities/database-triggers)
- [MongoDB University](https://learn.mongodb.com/)
- [MongoDB University: Intro to MongoDB Change Streams](https://learn.mongodb.com/courses/intro-to-mongodb-change-streams)
- [MongoDB Manual: Change Streams](https://www.mongodb.com/docs/manual/changeStreams/#change-streams)

---

← Previous: — | Next: [Get Started](https://github.com/mongodb-industry-solutions/kozen-trigger/wiki/Get-Started) →

---