# ms install and test commands

DIGAMMA_EVAL_MS_INSTALL

From the repository root, install the dependencies using the pinned pnpm version and lockfile:

```sh
pnpm install --frozen-lockfile
```

Run the full test suite with:

```sh
pnpm test
```

The full test command runs both the Node.js and Edge-runtime Jest suites. It is intended for the evaluation harness and was not run while preparing this document.
