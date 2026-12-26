# Contributing

Bug reports, ideas and pull requests are welcome in every Bitanon project.
This guide applies to repositories that don't have their own.

## Before you write code

- **Bug:** open an issue with the smallest example that shows it, the version
  you use and your platform.
- **Small fix:** send the pull request directly.
- **New feature or larger change:** open an issue first, so we can agree on it
  before you spend time on it.
- **Security problem:** don't open an issue. Follow the
  [security policy](https://github.com/bitanon/.github/blob/main/SECURITY.md).

## Pull requests

1. Read the repository's `guides/contributing.md` or `AGENTS.md`, if it has
   one. They list the setup steps and the checks that must pass.
2. Keep each pull request to one change.
3. Add a test. For a bug, write one that fails without your fix.
4. For hashes, ciphers and encodings, take the expected value from outside the
   code: a test vector from the specification, or the output of another
   implementation. Say which one in the test.
5. If `CHANGELOG.md` has a `# _next_` section, add a line there.

A change to the output of an existing algorithm or file format can break data
that people have already stored, so always discuss it in an issue first.

By contributing, you agree that your work is released under the license of the
repository you contribute to.
