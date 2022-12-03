The [Black and isort PR](https://github.com/sot/eng_archive/pull/241) for `eng_archive` should serve as the canonical example of this update.

A basic overview of configuration changes is below. These can be copied from the `eng_archive` example:

- Update `.github/workflows/flake8.yml`
- New `pyproject.toml`
- New `.pre-commit-config.yaml`

Based on experience from the astropy black project, the changes should done as follows, with a commit between each step:
```
isort
black --skip-string-normalization --preview
black
```

The `--preview flag` enables the [black preview functionality](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#preview-style). Circa 2022 this includes very useful string munging to get strings within the width limit and generally does a slightly better job with formatting. In the future the features which were `preview` in 2022 may become the default, so 

The final black run does all the single-quote to double-quote changes. In addition, there are a few things that plain black changes from what is in `--preview`. Since the default is running plain black, we need to make those changes those now.

Finally, you will want to enable pre-commit in that repo with the following:
```
pre-commit install
```
If `pre-commit` is not available as a command in Ska3, it is safe to install it with `pip` via `pip install pre-commit`.