# pnpm install and test

DIGAMMA_EVAL_MS_INSTALL

From the repository root, install the locked dependencies with:

```bash
pnpm install --frozen-lockfile
```

Run the full test suite with:

```bash
pnpm test
```

The full test command runs both the Node.js and Edge Runtime Jest suites. It is
intended for the evaluation harness and was not run while preparing this file.
