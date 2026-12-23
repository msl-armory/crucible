# Security

## Report a vulnerability

Report it privately through GitHub: [Report a vulnerability](https://github.com/msl-armory/crucible/security/advisories/new). Only the maintainers see the report. Don't open a public issue, pull request or discussion for it.

A useful report gives:

- what an attacker can do
- the version or commit
- the steps, or a test, that reproduce it

## What happens next

- You get an answer within 14 days that says whether we confirm the flaw.
- A confirmed critical flaw gets a fix on `main` within 7 days of confirmation.
- A confirmed flaw rated medium or high gets a fix on `main` within 60 days of the report.
- We publish a GitHub security advisory with the fix, and credit you unless you'd rather not be named.

Please don't disclose the flaw publicly until the fix is out.

## Supported versions

Only the current `main` branch gets security fixes.

## Scope

In scope: everything in this repository, including its workflows.

Out of scope: flaws in GitHub or in a dependency. Report those to their own projects, and tell us if crucible needs a change because of one.

crucible runs the test files you give it, with your permissions. Running an untrusted test file is unsafe by design, not a vulnerability.
