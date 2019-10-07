## Quickstart

https://flight-manual.atom.io/

## Hints

- On Mac you may need to install the shell commands `atom` and `apm` via `Atom` => `Install Shell Commands`.
- Package preferences are found via `Preferences` => `Packages`, not in the main `Packages` menu item.
- The `git` integration is quite good:
  - File staging / commit flow is good.
  - Very easy and convenient to pick hunks within a file
  - Merge conflict resolution during rebase is very nice.
- Typical usage is to change dir into a git repo and then do `atom .` or `atom <filename>`.  Atom will remember projects like this and they can be opened from `File` => `Reopen Project` later.
- Find file (Cmd-P or ctrl-P) is the quick way to open files in a project rather than finding in the Tree view.
- When opening a file from Tree view you should usually *double-click* on it. Single click opens it in preview-mode so it will disappear the next time to you open a file.
- Welcome Guide is good (`Help` => `Welcome Guide`)
- Don't forget to [set up your pycodestyle and flake8](https://occweb.cfa.harvard.edu/twiki/bin/view/Aspect/SkaPython#Check_and_maintain_PEP8_and_flak)

## Installing Atom

On mac just do the usual download from the main Atom web site.  If there is an option
to install shell commands, choose Yes.

## Packages

Install the following packages using `Atom` => `Preferences`, then hit `+Install`:

- autosave-onchange
- busy-signal
- intentions
- language-matlab [optional]
- language-restructuredtext [optional]
- linter
- linter-ui-default
- linter-flake8
- python-indent

## Config

With those packages installed, update your Atom configuration via `Atom` => `Config...`:
```
"*":
  "autosave-onchange": {}
  core:
    disabledPackages: [
      "autocomplete-atom-api"
      "autocomplete-plus"
    ]
    ignoredNames: [
      ".git"
      ".hg"
      ".svn"
      ".DS_Store"
      "._*"
      "Thumbs.db"
      "desktop.ini"
      "*~"
      ".cache"
      "__pycache__"
      "*.egg-info"
      ".idea"
    ]
    openEmptyEditorOnStart: false
    projectHome: "~/git"
    telemetryConsent: "limited"
    themes: [
      "atom-light-ui"
      "atom-light-syntax"
    ]
  editor:
    fontSize: 12
    invisibles: {}
    preferredLineLength: 100
    showIndentGuide: true
    tabLength: 4
  "exception-reporting":
    userId: "6cfa4b61-07a9-955b-1135-0bdd8bb2b5bf"
  linter:
    errorPanelHeight: 22
  "linter-flake8":
    executablePath: "~/miniconda3/bin/flake8"   # <== wherever flake8 lives
    maxLineLength: 100
    projectConfigFile: [
      "~/.config/flake8"
    ]
  "linter-ui-default":
    hidePanelWhenEmpty: false
    panelHeight: 216
    statusBarRepresents: "Current File"
  "tree-view":
    hideIgnoredNames: true
    hideVcsIgnoredFiles: true
  welcome:
    showOnStartup: false
```

