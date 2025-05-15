Following is a checklist of common issues that can be checked by a developer prior to requesting code review.

## Don't repeat yourself (DRY)

Any time you find yourself copy/pasting lines of code, ask yourself if this can be factored out. Sometimes it may be less obvious but DRY still applies, for example:
```
if dat is not None:
    dat.write(Path(data_root) / "notes.csv", format="ascii.csv", overwrite=True)
else:
    dat = Table.read(Path(data_root) / "notes.csv", format="ascii.csv")
```
Here `Path(data_root) / "notes.csv"` is repeated. This is bad because it requires checking that the file path in the two cases is actually the same instead of single-sourcing it.
```
# Using a "_path" suffix can be handy to remember it is a path, 
# though VS code will also tell you.
notes_path = Path(data_root) / "notes.csv"
if dat is not None:
    dat.write(notes_path, format="ascii.csv", overwrite=True)
else
    dat = Table.read(notes_path, format="ascii.csv")
```
