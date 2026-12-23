# Accessibility

crucible is a command-line tool. For most people, accessibility here means its output, its error messages and its documentation. Everyone should be able to use them, including people who use a screen reader, a braille display, magnification or voice control.

## What we aim for

- **Plain output.** Results are lines of text, and nothing depends on color alone: each outcome has its own marker. Color is on only in a terminal, and `NO_COLOR=1` turns it off.
- **ASCII markers.** `--ascii` prints `ok`, `FAIL` and `skip` in place of symbols that a screen reader may not read well.
- **Readable docs.** Headings are in order, links say where they go, and a picture or diagram has a description in the text.

These are working goals. We don't claim conformance to WCAG or another standard.

## Report a barrier

Open an issue with the [accessibility form](https://github.com/msl-armory/crucible/issues/new?template=accessibility.yml). Say what you were trying to do and what got in the way. You never need to describe a disability or share personal information.

We aim to fix a barrier that stops you from completing a task within 30 days, one that has a workaround within 60 days, and anything smaller within 90 days. If we'll miss a date, we say why on the issue and give a new one.

## Known limitations

None that we know of. Please open an issue if you find one.
