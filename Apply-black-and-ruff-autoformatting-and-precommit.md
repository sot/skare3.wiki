The [Black and ruff PR](https://github.com/sot/agasc/pull/158) for `agasc` should serve as the canonical example of this update.

**TO DO: put all these file into `skare3/templates` instead.**

A basic overview of configuration changes is below. These can be copied from the `agasc` example:

- Update `.github/workflows/python-linting.yml`
- Delete existing `flake8.yml`
- New `pyproject.toml`
- New `ruff.toml`
- New `.pre-commit-config.yaml`

### Black

Based on experience from the astropy black project, the `black` changes should done as follows, with a commit between each step:
```
pre-commit autoupdate  # Brings .pre-commit-config.yaml up to date w/ latest versions
black --skip-string-normalization --preview .
black .
```

The `--preview flag` enables the [black preview functionality](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#preview-style). Circa 2022 this includes very useful string munging to get strings within the width limit and generally does a slightly better job with formatting. In the future the features which were `preview` in 2022 may become the default, so 

The final black run does all the single-quote to double-quote changes. In addition, there are a few things that plain black changes from what is in `--preview`. Since the default is running plain black, we need to make those changes those now.

### Ruff

```
ruff --fix .
```
Now carefully review all these changes! It is possible that some of them break the code. You can revert any controversial ones and instead use `# noqa` comments to make ruff ignore them. Once you are happy here make a commit with just auto-fixes.

Now keep doing `ruff .` and fixing the problems until it is clean. Commit the by-hand fixes.

### Pre-commit

Finally, you will want to enable pre-commit in that repo with the following:
```
pre-commit install
```
If `pre-commit` is not available as a command in Ska3, it is safe to install it with `pip` via `pip install pre-commit`.