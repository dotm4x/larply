# Agent guidelines

- Follow [CONTRIBUTING.md](./CONTRIBUTING.md) for workspace conventions. Check for more specific instructions in directories being changed.
- Inspect existing code and preserve unrelated work. Keep changes focused and update affected documentation and tests.
- Keep package-specific dependencies, scripts, and tests in their owning workspace.
- Run the relevant checks and report failures or checks that could not be run.
- Address type and lint errors without suppressing them.
- Do not add `Co-authored-by` trailers to commit messages.
- Place tests under `tests/` alongside `source/` in each workspace, mirroring source paths.
