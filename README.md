# totag

totag checks environment files for ini guard problems and prints a short, stable report you can diff in CI.

totag: compact env utility for ini guard (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ini guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/totag/releases) and [wiki](https://github.com/fehoz/totag/wiki)

## Why

Two details cause most bugs here. First, secrets end up in .env files that get committed. Second, multi-line values need quotes and are often mishandled.

## Usage

```sh
npx totag input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/totag
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping.

## Example report

```
totag: variable 1: fix - secrets end up in .env files that get committed
totag: variable 2: ok - multi-line values need quotes and are often mishandled
totag: variable 3: fix - variable expansion like ${VAR} is loader-specific
totag: variable 4: ok - duplicate keys silently override earlier ones
totag: variable 5: ok - export prefixes are accepted by some loaders and not others
totag: variable 6: warn - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
