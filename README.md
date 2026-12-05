# cubip

cubip validates calendar files for rrule diff and reports problems in a stable, sortable format.

Rrule diff checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rrule diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/cubip/releases) and [wiki](https://github.com/tahuq/cubip/wiki)

## The problem

Edge cases drive this project. Example one: VTIMEZONE blocks can disagree with the current IANA rules. Example two: UID collisions make clients merge unrelated events.

## Quick start

```sh
npx cubip sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- All-day events use DATE values, not midnight date-times.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/cubip
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

VTIMEZONE blocks can disagree with the current IANA rules. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. All-day events use DATE values, not midnight date-times. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes.

## Example run

```
[WARN] cubip event=1 VTIMEZONE blocks can disagree with the current IANA rules
[OK] cubip event=2 UID collisions make clients merge unrelated events
[OK] cubip event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] cubip event=4 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

cubip only handles rrule diff for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
