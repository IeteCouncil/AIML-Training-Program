# Contributing Guide

Thank you for improving the AIML Training Program. You can fix errors, improve explanations, add notebooks or resources, and submit training projects.

**Training participants:** for project uploads, follow the [submission guide](07_Training-Programs/2026/submission/README.md).

By taking part you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Workflow

1. Fork the repository and clone your fork.
2. Create a branch: `git checkout -b <type>/<short-name>`, for example `fix/rnn-typo` or `submission/asha-rao`.
3. Make one focused change.
4. Commit with a clear message: `Fix gradient formula in RNN04`.
5. Push and open a pull request against `main`.
6. Respond to review comments by pushing to the same branch.

For large additions (a new module or restructuring), open an issue first.

## Reporting a problem

Open an issue with the file path, the notebook cell or section, what you expected, what happened, and your Python and library versions.

## Notebook standards

- Run **Restart and Run All** before committing. It must finish without errors.
- Start with objectives, then explanation, code, and a short summary.
- Set random seeds so results can be reproduced.
- Use relative paths, never paths from your own computer.
- Add new dependencies to the module README.
- Name files `NN_Topic_Name.ipynb`, following the numbering of the module.

## Writing and code style

- Use simple, direct English and define terms at first use.
- Follow PEP 8 and use descriptive variable names.
- Credit the source of any borrowed figure, dataset or code, and check that its licence allows reuse.

## Do not commit

- API keys, passwords, tokens or `.env` files
- Personal or sensitive data
- Large datasets or model weights (GitHub rejects files over 100 MB); share a download link instead
- `venv/`, `__pycache__/`, `.ipynb_checkpoints/`
- Copyrighted books or papers you have no right to share; link to them instead

## Pull request checklist

- [ ] Change is focused and clearly described
- [ ] Code and notebooks run from start to finish
- [ ] No secrets or large files
- [ ] Sources are credited
- [ ] Documentation and [CHANGELOG](CHANGELOG.md) updated if needed
