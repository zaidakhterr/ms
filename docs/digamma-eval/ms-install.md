# Install and test validation

DIGAMMA_EVAL_MS_INSTALL

Install the dependencies from the repository lockfile with:

```sh
pnpm install --frozen-lockfile
```

This install command was validated with the pinned pnpm version. Run the full
Node.js and edge-runtime test suite with:

```sh
pnpm test
```

The full test suite is intended to be run by the evaluation harness.
