# Onobhala

**Everything happening in your startup, in one place, before you ask.**

Onobhala is an open source, self-hostable digital secretary for founders and indie hackers. It connects to the tools you already use (payments, analytics, error tracking, uptime, support) and shows the state of your business on one screen. It sends a daily digest and alerts you when something needs attention.

Built by [MahLogic Africa](https://github.com/mahlogic).

> **Status:** early development. We are validating the problem with founders and building the first version. Expect things to change.

## Why Onobhala

- **Private by default.** You host it, you keep your data and API keys. No telemetry unless you opt in.
- **Read-only.** Onobhala only reads from your tools. It never takes actions on your behalf.
- **Light.** One Rust binary that runs comfortably on a small VPS.
- **Extensible.** Adding a new integration should take a weekend, not a month.

## Repositories

| Repo                                           | What it is                                                        |
| ---------------------------------------------- | ----------------------------------------------------------------- |
| [`server`](https://github.com/Onobhala/server) | The Rust server: API, scheduler, sync workers, alerts and digests |
| [`web`](https://github.com/Onobhala/web)       | PWA frontend                                                      |

<!--| [`desktop`](https://github.com/Onobhala/desktop)                           | Desktop client built with Tauri                                   |
| [`plugin-sdk`](https://github.com/Onobhala/plugin-sdk)                     | Rust SDK for building integrations                                |
| [`integrations`](https://github.com/Onobhala/integrations)                 | Official integrations                                             |
| [`integration-template`](https://github.com/Onobhala/integration-template) | Starter template for your own integration                         |-->

## Get involved

- **Are you a founder or indie hacker?** We would like to hear how you keep track of your business today. Open a discussion or get in touch.

<!--- **Are you a developer?** Start with the [`integration-template`](https://github.com/Onobhala/integration-template) and the contributing guide.-->

- **Found a security issue?** Please do not open a public issue. See our [security policy](https://github.com/Onobhala/.github/blob/main/SECURITY.md).

Read our [contributing guide](https://github.com/Onobhala/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/Onobhala/.github/blob/main/CODE_OF_CONDUCT.md) before opening a pull request.

---

An open source project by **MahLogic Africa**.
