# Reproduce a discrepancy

Start with a working example on an unmodified copy. Run `node try-case.mjs` and preserve its exit code. The [replay notes](docs/replay.md) distinguish individual decisions from the complete rehearsal.

## Try one change

In a private copy set the delay to five, then six. At five the fallback still exists. At six it has expired. At a safe delay try weights of 1, 4 and 5 for yes, no and silence. Exactly 10% yes cannot justify asking.

## What makes a useful report

- Record the version and runtime, the command, and one fictional input that isolates the problem.
- State the decision you expected and the governing rule. Describe the actual result, which field differs and who would act on it.
- Include the smallest proposed correction and an example that should stay unchanged. Preserve the existing terms.

[Safe use](SECURITY.md) · [Overview](README.md)
