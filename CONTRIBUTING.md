# Contributing

Thanks for your interest in contributing. This guide applies to every repository under [astreus-ai](https://github.com/astreus-ai) that does not ship its own `CONTRIBUTING.md`.

By participating, you agree to follow the [Code of Conduct](https://github.com/astreus-ai/.github/blob/main/CODE_OF_CONDUCT.md).

## Before you start

- **Questions and ideas:** use the repository's **Discussions** tab.
- **Bugs:** search existing issues first, then open a new one with the bug report form.
- **Larger changes:** for new features, refactors, or anything that changes public APIs or behavior, start a discussion or open an issue first so the approach can be agreed on before you invest time in it.
- **Security issues:** never open a public issue. Follow the [Security Policy](https://github.com/astreus-ai/.github/blob/main/SECURITY.md) and report privately through the repository's **Security** tab.

Small fixes such as typos, broken links, or clear bugs with an obvious fix can go straight to a pull request.

## Making a change

1. Fork the repository and clone your fork.
2. Create a branch from the default branch with a descriptive name, for example `fix/memory-retrieval-limit` or `feat/graph-node-retry`.
3. Follow the repository's README for setup, environment variables, and the commands used to build, lint, type-check, and test.
4. Make your change and run those checks locally before pushing.
5. Push your branch and open a pull request against the default branch.

## Pull request guidelines

- Keep each pull request focused on one change. Split unrelated fixes into separate pull requests.
- Follow the existing code style, structure, and naming of the repository.
- Add or update tests when you change behavior, and update docs or the README when you change usage.
- Describe what changed, why, and how you tested it, and link the related issue or discussion.
- Never commit secrets, private keys, `.env` files, or other credentials.
- Make sure CI passes. If a check fails, push fixes to the same branch.

Maintainers may ask for changes before merging. Thanks for helping improve these projects.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you are contributing to.
