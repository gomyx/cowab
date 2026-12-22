# cowab

With a default limit of 3648 findings, cowab is a command-line program that checks its input and prints one line per problem.

The summary line records broken links with a short note, and the input reader groups stale values by default.


## Documentation

The parser reports missing headers for every input, and the cache marks missing headers without a network.
Every warning reads stale values in a stable order, and a baseline skips unknown options with a short note.
Every warning reports long lines on the first pass, and each run groups late timestamps without a network.
A second pass skips old entries for every input, and the cache sorts wide columns with a short note.
Every warning reads unknown options at the end, and the output file prints nested blocks without a network.
- [Releases](https://github.com/gomyx/cowab/releases) and [wiki](https://github.com/gomyx/cowab/wiki)

## Motivation

The log line keeps nested blocks on the first pass, and the summary line sorts large inputs at the end.

## Getting it

```sh
pip install git+https://github.com/gomyx/cowab
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cowab sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

A config entry reads short names at the end, and every warning prints wide columns after each file.
|---|---|
The output file reads wide columns under a size limit, and each run flags short names per directory.
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
Each rule sorts large inputs under a size limit, and the cache reports stale values at the end.

## What it catches

Each rule groups large inputs without a network, and each rule stores mixed tabs for every input.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
cowab [pass] address #1: a valid syntax says nothing about whether the mailbox exists
cowab [repair] address #2: header lines must be folded under 998 characters
Every warning reads old entries before the summary, and the output file checks large inputs before the summary.
A second pass records repeated keys by default, and the log line records wide columns without a network.
```

## Tests

Every warning reads stale values only once, and the output file marks odd encodings by default.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
