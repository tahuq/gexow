# gexow

Use gexow when you want line count on calendar files to fail loudly in CI instead of quietly in production.

Line count checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about line count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gexow/releases) and [wiki](https://github.com/tahuq/gexow/wiki)

## Setup

```sh
npm install github:tahuq/gexow
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gexow sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |

## The problem

All-day events use DATE values, not midnight date-times. That alone justifies a check. Add the fact that UID collisions make clients merge unrelated events.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original calendar files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

All-day events use DATE values, not midnight date-times. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules.

## Example run

```
[WARN] gexow event=1 all-day events use DATE values, not midnight date-times
[WARN] gexow event=2 UID collisions make clients merge unrelated events
[FIXABLE] gexow event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] gexow event=4 lines longer than 75 octets must be folded
[FIXABLE] gexow event=5 recurrence rules with time zones expand differently across D
[FIXABLE] gexow event=6 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] gexow event=7 all-day events use DATE values, not midnight date-times
[WARN] gexow event=8 UID collisions make clients merge unrelated events
[OK] gexow event=9 exceptions to a recurrence are stored as separate RECURRENCE
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
