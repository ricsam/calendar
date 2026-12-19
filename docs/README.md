# Documentation

This directory is a Mintlify documentation project.

```bash
bun run docs:dev
```

The command runs the Mintlify CLI from this directory through `bunx`; no docs runtime is added to the published calendar package. It takes the newest Mintlify CLI published at least three days ago, the same supply-chain policy as `bunfig.toml` (which `bunx` does not read), and turns off the CLI's self-update, which would skip that policy.
