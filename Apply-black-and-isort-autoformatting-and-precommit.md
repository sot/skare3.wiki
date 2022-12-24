The [Black and isort PR](https://github.com/sot/eng_archive/pull/241) for `eng_archive` should serve as the canonical example of this update.

A basic overview of configuration changes is below. These can be copied from the `eng_archive` example:

- Update `.github/workflows/flake8.yml`
- New `pyproject.toml`
- New `.pre-commit-config.yaml`

### pyproject.toml content
```
[tool.black]
include = '\.pyi?$'
exclude = '''
/(
    \.git
  | \.mypy_cache
  | \.tox
  | \.venv
  | \.vscode
  | \.eggs
  | _build
  | buck-out
  | build
  | dist
  | docs
)/
'''

[tool.isort]
profile = "black"
```

### .pre-commit-config.yaml content
```
repos:
-   repo: https://github.com/psf/black
    rev: 22.12.0
    hooks:
    - id: black
      language_version: python3.8

-   repo: https://github.com/pycqa/isort
    rev: 5.11.4
    hooks:
      - id: isort
        name: isort (python)
```

Based on experience from the astropy black project, the changes should done as follows, with a commit between each step:
```
pre-commit autoupdate  # Brings .pre-commit-config.yaml up to date w/ latest versions
isort .
black --skip-string-normalization --preview .
black .
```

The `--preview flag` enables the [black preview functionality](https://black.readthedocs.io/en/stable/the_black_code_style/future_style.html#preview-style). Circa 2022 this includes very useful string munging to get strings within the width limit and generally does a slightly better job with formatting. In the future the features which were `preview` in 2022 may become the default, so 

The final black run does all the single-quote to double-quote changes. In addition, there are a few things that plain black changes from what is in `--preview`. Since the default is running plain black, we need to make those changes those now.

Finally, you will want to enable pre-commit in that repo with the following:
```
pre-commit install
```
If `pre-commit` is not available as a command in Ska3, it is safe to install it with `pip` via `pip install pre-commit`.