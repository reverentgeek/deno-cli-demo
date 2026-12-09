# Deno 2 CLI Demo

The sample code for my tutorial [Build a Command-Line Application using Deno 2.0](https://reverentgeek.com/build-a-command-line-application-with-deno-2/). It starts with "hello world" and builds up to a CLI with flags, help text, prompts for credentials, progress spinners, and a single executable you can hand to someone who doesn't have Deno installed.

## What's inside

Each file is a step in the tutorial:

| File | What it shows |
| --- | --- |
| `hello.ts` | The smallest possible Deno program |
| `add.ts` | Reading command-line arguments, flags and switches with `parseArgs` from `@std/cli` (try `deno run add.ts 3 4 --what=up -t -y no`) |
| `sum.ts` | Validating arguments, `--help` and `--version` flags, and reading the version from `deno.json` |
| `updater.ts` | A more realistic CLI: `--input` and `--output` options with defaults, credentials from `.env` or a prompt (with the password hidden), and fake long-running tasks |
| `taskRunner.ts` | The spinner helper that `updater.ts` uses |

## Running it

You'll need [Deno 2](https://docs.deno.com/runtime/getting_started/installation/). Deno downloads the `@std` packages the first time you run something, so there's no install step.

```sh
deno run hello.ts
deno run sum.ts 1 2 3
```

```text
1 + 2 + 3 = 6
```

`updater.ts` reads `MY_APP_USER` and `MY_APP_PASSWORD` from the environment or a `.env` file, and prompts for whichever is missing. The `updater` task runs it with the permissions it needs:

```sh
deno task updater --input ducks.csv
```

To compile it into a standalone executable named `updater`:

```sh
deno task build
./updater --help
```

> **Note:** `deno task build` compiles for the machine you run it on. Add `--target` to the `deno compile` command in `deno.json` to build for another operating system.

`notes.md` has the scratch notes I kept while writing the tutorial.

## Status

Finished, and it still runs on current Deno 2 releases. The tutorial is the best place to start, since it explains each step.
