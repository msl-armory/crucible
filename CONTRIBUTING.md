# Contributing

Thanks for helping with crucible. Everyone who takes part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Report a bug or ask for a feature

Open an [issue](https://github.com/msl-armory/crucible/issues). For a bug, give the version (`crucible.sh --version`), your bash version, what you did, what you expected and what happened. Questions are welcome as issues too.

Report a security flaw through [SECURITY.md](SECURITY.md), never in a public issue.

## Propose a change

For anything larger than a small fix, open an issue first, so we can agree on the design before you write the code. Then send a pull request against `main`. Write its title in the imperative and say what changes, such as "Fix the retry timeout".

## Build and test

There is nothing to build. You need bash 4 or later, and [ShellCheck](https://www.shellcheck.net).

```sh
bash plugins/crucible/crucible.sh examples/ tests/
shellcheck --exclude=SC2329,SC2317 plugins/crucible/crucible.sh examples/*.sh tests/*.sh
```

## What a pull request needs

CI must pass before a pull request merges:

- **Tests**: the examples and self-tests pass on Linux and Windows.
- **ShellCheck**: it reports nothing.
- **Issue**: the description has a `Fixes` line, as described below.

## Link the issue

Each pull request's description needs a line that names the issue it fixes, so that GitHub closes the issue on merge:

```text
Fixes #123
```

Write `Fixes N/A` if there is no issue. The `issue` check enforces this. The commit-msg hook asks for the same line in each commit message. Turn the hooks on once per clone:

```sh
git config core.hooksPath .githooks
```

## Tests

Tests come with the change. New behavior gets tests of that behavior, and a bug fix gets a test that fails without the fix.

## Code and docs

- If users will see the change, update the [README](README.md) or say in the pull request which [wiki](https://github.com/msl-armory/crucible/wiki) page needs to change.
- A new flag goes in two places in `crucible.sh`: the comment at the top and the `--help` text.
- Keep the runner to one file, with no dependencies beyond bash 4 and standard tools.

## License

crucible is licensed under the [MIT License](LICENSE). By sending a pull request, you agree that your contribution is licensed under the same terms.
