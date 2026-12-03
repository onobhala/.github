# Contributing to Onobhala

Thank you for helping build Onobhala. This guide covers how to contribute across all repositories in the organization. Individual repositories may add their own build and test instructions, so check the repo's README and `CONTRIBUTING.md` too.

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Talk to us if you are a founder.** Feedback on how you track your business today is as valuable as code.
- **Report bugs and request features** using the issue forms.

<!--- **Build an integration.** Start from [`integration-template`](https://github.com/Onobhala/integration-template).-->

- **Improve docs.** Fixes to unclear instructions are always welcome.
- **Fix issues.** Look for `good first issue` and `help wanted`.

For security problems, do not open an issue. Follow the [Security Policy](SECURITY.md).

## Before you start

1. **Search existing issues** to avoid duplicates.
2. **Open an issue first** for anything beyond a small fix, so we can agree on the approach before you invest time.
3. **Ask for assignment** on the issue so two people do not work on the same thing.

New integrations should use the **New integration** issue form, which asks for the provider, auth type, and whether a read-only key is available.

## Development workflow

1. Fork the repository and create a branch from `main`:

    ```bash
    git checkout -b feat/short-description
    ```

    Suggested prefixes: `feat/`, `fix/`, `docs/`, `chore/`.

2. Make your changes in small, focused commits.
3. Run the checks listed in the repository's README before pushing. For Rust repositories this normally means:

    ```bash
    cargo fmt --check
    cargo clippy --all-targets -- -D warnings
    cargo test
    cargo deny check
    ```

4. Push your branch and open a pull request against `main`.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(paystack): add failed payment count metric
fix(scheduler): retry sync after rate limit
docs: clarify read-only key setup
```

## Sign your commits (DCO)

We use the [Developer Certificate of Origin](https://developercertificate.org/). It confirms you have the right to submit your work under the project's license. Add a sign-off to every commit:

```bash
git commit -s -m "feat: your message"
```

This adds a `Signed-off-by: Your Name <you@example.com>` line. Pull requests with unsigned commits cannot be merged.

## Pull requests

A good pull request:

- Explains **what** changed and **why**, and links the related issue
- Is small enough to review in one sitting
- Includes tests for new behavior and bug fixes
- Updates documentation when behavior changes
- Passes CI

Pull requests are squash-merged, so your PR title should follow the Conventional Commits format. A maintainer will review as soon as they can. Please be patient, since this is an early-stage project, and respond to feedback in the same thread.

## Security rules for all code

Onobhala handles credentials, so these are non-negotiable:

- **Never commit secrets,** including real API keys in tests, fixtures, or examples. Use obviously fake values.
- **Never log secrets,** tokens, or full request headers.
- **Read-only by default.** Integrations must not perform write actions in connected tools.
- **Document minimum permissions** for every integration (scopes and key types required).
- **Isolate integrations.** An integration must never access another integration's credentials.
- **Handle failures visibly.** Sync errors must surface to the user, never fail silently, and must use backoff on rate limits.
- **Keep telemetry off.** No analytics or tracking without an explicit, documented opt-in.

## Adding an integration

1. Open a **New integration** issue and wait for a go-ahead.
2. Click **Use this template** on `integration-template`.
3. Implement the interface from `plugin-sdk`: metadata, connect, sync, widgets, and health.
4. Add tests using recorded or mocked responses, never live credentials.
5. Document the required credentials and minimum permissions.
6. Open a pull request against `integrations`.

## Getting help

Questions are welcome. See [SUPPORT.md](SUPPORT.md) for where to ask.

## License

By contributing, you agree that your contributions will be licensed under the license of the repository you are contributing to.
