# Repository Guidelines

## Commit Messages

All commits must follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional (scope)][!]: <description>
```

Allowed types: `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `perf`, `refactor`, `revert`, `style`, `test`.

Enable the repository commit-msg hook locally:

```sh
git config core.hooksPath .githooks
```
