## What does this PR do?

<!-- A short summary of the change and why it is needed. -->

## Related issue

<!-- Link the issue this addresses, e.g. "Closes #123". For anything beyond a small fix, please open an issue first. -->

## Type of change

- [ ] Bug fix
- [ ] New feature
- [ ] New integration
- [ ] Documentation
- [ ] Refactor or chore

## How was this tested?

<!-- Describe the tests you added or ran. Integrations should use recorded or mocked responses, never live credentials. -->

## Checklist

- [ ] PR title follows [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(paystack): add failed payment metric`
- [ ] All commits are signed off (`git commit -s`)
- [ ] Tests added or updated, and CI passes
- [ ] Documentation updated where behavior changed

### Security

- [ ] No secrets, real API keys, or tokens in the diff, tests, or fixtures
- [ ] No secrets or full request headers are logged
- [ ] Read-only: no write actions in connected tools
- [ ] Minimum permissions (scopes and key types) are documented, if this touches an integration
- [ ] Sync errors surface to the user and use backoff on rate limits, if this touches sync

## Screenshots or notes for reviewers

<!-- Optional. Add screenshots for UI changes, or anything reviewers should look at first. -->
