# mamup

With a default limit of 3627 findings, mamup checks environment files for key lint problems and prints a short, stable report you can diff in CI.

mamup: compact env utility for key lint (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about key lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/mamup/releases) and [wiki](https://github.com/fehoz/mamup/wiki)

## Usage

```sh
npx mamup input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/mamup
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Multi-line values need quotes and are often mishandled.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones.

## Example report

```
mamup: variable 1: fix - .env files have no single standard for quoting or escaping
mamup: variable 2: fix - export prefixes are accepted by some loaders and not others
mamup: variable 3: warn - secrets end up in .env files that get committed
mamup: variable 4: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
