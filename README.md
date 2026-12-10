# mz_cli

Command-line argument parsing utilities for Mozhi — pure Mozhi, no
dependencies. Turn a raw argv array into a structured result of flags and
positionals according to a declarative option spec, render usage text from
the same spec, detect help requests, and map a parse result to a process
exit code.

Every function validates its arguments first and returns a structured
`{ok: false, error: "..."}` result for invalid input, so no call can
abort the interpreter.

## Install

```
mz i github:mozhi-cb/mz_cli@v1.0.0
```

## Quick start

```
import mz_cli

let spec = [
    {name: "verbose", short: "v", desc: "Enable verbose output"},
    {name: "out", short: "o", value: true, desc: "Output file"}
]
let r = mz_cli.parse_args(["build", "--verbose", "-o", "dist.out", "src"], spec)
echo(r.flags["verbose"])         // true
echo(r.flags["out"])             // "dist.out"
echo(string(r.positionals))      // [build, src]
echo(mz_cli.exit_code_for(r))    // 0
echo(mz_cli.is_help_requested(["--help"]))  // true
echo(mz_cli.usage_text(spec))
```

Run the bundled demo:

```
mozhi run examples/demo.mz
```

## API

An option **spec** is an array of maps, one per option:

- `name` (required string) — long option name, bare-key characters only
  (letters, digits, `-`, `_`).
- `short` (optional single-character string) — short option letter.
- `value` (optional boolean) — `true` when the option takes a value;
  defaults to `false` (a plain boolean flag).
- `desc` (optional string) — description shown by `usage_text`.

Supported argv forms: `--flag`, `--key=value`, `--key value`, `-x`,
grouped boolean shorts `-abc`, attached short values `-oVALUE`, the `--`
terminator (everything after it is positional), and the lone `-` token
(treated as a positional). Unknown options, repeated options, missing
values, and `--flag=value` on a boolean flag are errors. Boolean flags
default to `false` and value options default to `null` in the `flags` map.

### parse_args(argv, spec)

Parses `argv` (array of strings) against `spec`. Returns
`{ok: true, flags: map, positionals: array, error: ""}` on success and
`{ok: false, flags: {}, positionals: [], error: "<specific message>"}`
on failure — for unknown/repeated options, missing values, non-array or
non-string argv, and invalid spec entries (missing name, bad bare-key
characters, multi-character shorts, duplicate names or shorts).

```
mz_cli.parse_args(["-o", "f.txt"], [{name: "out", short: "o", value: true}]).flags["out"]  // "f.txt"
```

### usage_text(spec)

Renders a usage block from `spec`: an `Options:` header plus one aligned
line per option (`  --name, -s <value>  desc`). Returns the text on
success, `{ok: false, error: "..."}` for invalid specs. The empty spec
renders as `"Options:"`.

```
mz_cli.usage_text([{name: "verbose", desc: "Be loud"}])  // "Options:\n  --verbose  Be loud"
```

### exit_code_for(result)

Maps a `parse_args` result to an exit code: `0` when `result.ok` is
`true`, `1` when `result.ok` is `false`, `2` when `result` is not a
usable result map (non-map, or missing the `ok` field).

```
mz_cli.exit_code_for({ok: false, error: "bad usage"})  // 1
```

### is_help_requested(argv)

Predicate: `true` when `argv` (array of strings) contains `-h` or
`--help` as a whole token before any `--` terminator; `false` otherwise
(including non-array input or non-string tokens).

```
mz_cli.is_help_requested(["build", "--help"])  // true
```

## Testing

```
mozhi test
```

The suite covers every supported argv form, defaults, the `--`
terminator, spec validation, usage rendering, help detection and exit
codes, plus one invalid-input case per rejection path; it finishes with
`mz_cli: all tests passed`.

## License

MIT — Copyright (c) 2026 mozhi-cb
