# ms installation and tests

DIGAMMA_EVAL_MS_INSTALL

From the repository root, install the dependencies with the pnpm version declared in `package.json`:

```sh
pnpm install
```

The validated command for the full test suite is:

```sh
pnpm test
```

This runs both the Node.js and edge-runtime test suites. The full suite is intended to be run by the evaluation harness.
