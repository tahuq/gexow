# gexow

gexow handles repeat key for INI and config files with no configuration and no third-party packages.

gexow - repeat key for INI and config files, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Running it

```sh
python -m gexow sample.ini
```

From code:

```python
from main import run

code = run(["--write", "sample.ini"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Section names may or may not be case-sensitive. On top of that, keys outside any section are accepted by some parsers and rejected by others.

## Getting it

```sh
pip install git+https://github.com/tahuq/gexow
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- There is no INI standard; every parser picks its own comment and escape rules.
- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N settings |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed setting by setting, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on INI and config files

Section names may or may not be case-sensitive. Keys outside any section are accepted by some parsers and rejected by others. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature.

## Sample output

```
gexow [repair] setting #1: section names may or may not be case-sensitive
gexow [pass] setting #2: keys outside any section are accepted by some parsers and re
gexow [repair] setting #3: there is no INI standard; every parser picks its own comment
gexow [note] setting #4: inline comments after a value are part of the value for some
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- main: work in progress.
