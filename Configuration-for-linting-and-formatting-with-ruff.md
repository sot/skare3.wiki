This includes the steps to add or modify configuration files to use `ruff` for code formatting and linting.

### skare3 repo

First make sure that https://github.com/sot/skare3/pull/1202 has been merged or that your `skare3` repo is checked out with that PR.
In these instructions it is assumed that this repo is located at `~/git/skare3`.


### ruff branch
As usual start by making a branch from the latest master:
```
git switch master
git pull
git switch -c ruff
```

### pyproject.toml
If this file exists then examine the file. Any tool setups for `black`, `isort`, `pyright` or `ruff` should be removed.
Most commonly that means deleting the entire file.
```
# If ONLY black, isort, ruff, pyright configs exist, otherwise edit it.
git rm pyproject.toml
```
### ruff.toml
```
cp ~/git/skare3/templates/ruff.toml ./
git add ruff.toml
```

### pyrightconfig.json
This has a configuration setting to prevent VS code `pyright` from running on Notebooks where it
tends to produce many false warnings.
```
cp ~/git/skare3/templates/pyrightconfig.json ./
git add pyrightconfig.json
```

### Python formatting and linting CI actions
```
mkdir -p .github/workflows
cp ~/git/skare3/templates/.github/workflows/python-*.yml .github/workflows
git add .github/workflows/python-*.yml
git rm .github/workflows/black.yml
git rm .github/workflows/flake8.yml
```

### Pre-commit
```
cp ~/git/skare3/templates/.pre-commit-config.yaml ./
git add .pre-commit-config.yaml
```

### Commit all the configuration file updates
```
git commit --no-verify -am "Update for linting and formatting with ruff"
```

### Update the code format
This step is not strictly required but as of 2023-Nov this will fix a few things that
ruff does not. Examples include things like `"part one of string" "part two of string"` and unnecessary parentheses.
```
black --preview --extend-exclude=docs .
```

Now format with ruff:
```
ruff format .
```
After you have reviewed the changes and are satisified then commit:
```
git commit --no-verify -am "Format with ruff"
```

### Check code linting
This step requires a little thinking and experience. The starting point is:
```
ruff .
```
You will typically see lots of warnings. Some of them need to be fixed, some should be fixed and some should be ignored.
