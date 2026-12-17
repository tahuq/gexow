# Using gexow

This usage guide shows how to run gexow on calendar files, from a one-off line count check to a step in a CI job.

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
