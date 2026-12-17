# Using talex

This usage guide shows how to run talex on XML documents, from a one-off cdata lint check to a step in a CI job.

```sh
npx talex sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |
