# Architecture

crucible is a bash test runner in one file, `plugins/crucible/crucible.sh`. It also ships as a Claude Code plugin, with a skill that teaches an agent its conventions. The [README](README.md) introduces it, and the [wiki](https://github.com/msl-armory/crucible/wiki) is the full documentation.

## Layout

- **`plugins/crucible/`**: the plugin. It holds the runner, the plugin manifest and the `writing-bash-tests` skill.
- **`.claude-plugin/marketplace.json`**: makes the repository installable as a plugin marketplace.
- **`examples/`**: a small script and its tests.
- **`tests/`**: crucible's tests of itself, run with crucible.

## How a run works

1. Discovery finds files named `*_test.sh` under the paths given, or under the current directory.
2. The runner checks each file with `bash -n`, so that a syntax error counts as a failure. Then it sources the file.
3. Each `test_` function runs in a subshell of its own, with `set -e` on and a fresh temporary directory as its working directory. If the file defines `setup`, it runs before each test. `teardown` runs after each test that passes.
4. The subshell's exit code decides the outcome: 0 passes, 77 is a skip, and anything else fails.
5. The runner prints a summary, and exits with 1 if any test failed.

`run` executes a command without failing the test, and captures its status, stdout and stderr. The assertions read that capture, and print it when they fail.

## Design decisions

- **One file, with no dependencies beyond bash 4 and standard tools.** You can copy it into a repository.
- **Tests are plain functions.** There is no test syntax to translate, so `bash -n`, `set -x` and `grep` work on test files.
- **A subshell per test.** Variables and directory changes in one test can't reach another.
- **No global `set -u`.** The runner sources your files, so it doesn't impose strict variable checks on them.
- **Tests run one at a time.** [Out of scope](https://github.com/msl-armory/crucible/wiki/Out-of-scope) gives the reason, and lists what else the runner leaves out.
