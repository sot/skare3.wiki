This describes notes and actions related to development of the `Shiny` Ska3 distribution. The current definition of `shiny` is:

- Python 3.6.10
- Contains the latest releases of all the core dependencies. Currently numpy is at 1.18 but numpy 1.19rc1 is out and there will probably be a 1.19 release soon.
- Adds:
  - bootstrap-astropy for docs building
- Conda 4.8+
- Includes distributions built for linux (CentOS-7), MacOS (Catalina), Windows (Windows 10).

### To do / notes

- [ ] Console scripts don't work on Windows. Need to change packages with console scripts to be arch-specific.
- [ ] Make ska3-flight and ska3-core with the right versions
- [ ] Update `combine_arch.py` to work with Windows

### Installing

This is in flux, but the following should work to install the latest.  It will pull core packages from defaults, astropy, and sherpa channels.

#### Standalone
```
conda create -n ska3-shiny -c defaults -c astropy -c sherpa -c conda-forge \
 -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny ska3-flight-latest ska3-core-latest
```

#### Production (HEAD / GRETA)

As `aca` user:
```
# Version 4.5.4 is the last miniconda3 with Python 3.6
wget https://repo.anaconda.com/miniconda/Miniconda3-4.5.4-Linux-x86_64.sh
bash Miniconda3-4.5.4-Linux-x86_64.sh -b -p /proj/sot/ska3/shiny  

setenv PATH /proj/sot/ska3/shiny/bin:$PATH

# Need to upgrade conda and Python.
# Always use --override-channels since aca has defaults in .condarc that are wrong
# and potentially confusing now.
conda install -c https://repo.anaconda.com/pkgs/main/linux-64 \
      -c https://repo.anaconda.com/pkgs/main/noarch \
      --override-channels \
      conda=4.8.3 python=3.6.10

conda install --override-channels -c defaults -c astropy -c sherpa -c conda-forge \
      -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
      ska3-flight-latest ska3-core-latest
```

### Build process

#### Minimal build environment
```
conda install setuptools_scm gitpython conda-build
```

#### On MacOSX Catalina:

```
cd ~/git/skare3
git checkout shiny  # (or latest branch of shiny, e.g. shiny-pull-from-tag)

# Build everything at master
python ska_builder.py --tag master

# Special cases
python ska_builder.py --tag shiny Chandra.Time
python ska_builder.py --tag shiny mica
python ska_builder.py --tag shiny xija
python ska_builder.py --tag shiny cxotime
python ska_builder.py --tag shiny kadi
python ska_builder.py --tag shiny --github-org sot acis_thermal_check
python ska_builder.py --tag shiny --github-org sot backstop_history
python ska_builder.py --tag shiny --github-org sot acisfp_check

# Sync to ICXC (TODO make sure the content gets to ASPECT/ska3-conda/shiny as well)
rsync -av --exclude=.cache --exclude=work builds/ aca@kady:/proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny/
```

#### On linux (CentOS-7) and Windows-10
```
rm -rf builds
python ska_builder.py --tag shiny Chandra.Time
python ska_builder.py --tag shiny xija
python ska_builder.py --tag master Ska.Numpy
python ska_builder.py --tag ska3-core
python ska_builder.py --tag ska3-core-latest
python ska_builder.py --tag ska3-perl
rsync -av --exclude=.cache --exclude=work builds/ aca@kady:/proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny/
```

#### Refresh web package repo on kady as aca
```
# I thought that it was not req'd to do all platforms individually
# but it didn't seem to work otherwise.  BTW any conda 4.8+ should work.
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny
/export/tom/miniconda3/bin/conda index osx-64
/export/tom/miniconda3/bin/conda index linux-64
/export/tom/miniconda3/bin/conda index win-64
/export/tom/miniconda3/bin/conda index .
```

### Package details

`Chandra.Time` has a `shiny` branch that includes https://github.com/sot/Chandra.Time/pull/46 which changes the default behavior for times like `2001:001` (without hr/min/sec). Since this is likely to break some processing code, it is only being included in the shiny distribution.

### Migration hints

See https://github.com/sot/xija/pull/87 for an example.

#### Fixing times for the Chandra.Time default change

Many instances of times like `2001:001`, especially those in regression tests, need to be changed to a fully-qualified value like `2001:001:12:00:00`. These commands will do the trick, *but only do this within a git-configured directory so you can easily see the changes*.  See 
```
find . -name '*.py' | xargs perl -pi -e  "s/'([12]\d\d\d:\d\d\d)'/'\1:12:00:00'/g" 
find . -name '*.py' | xargs perl -pi -e  's/"([12]\d\d\d:\d\d\d)"/"\1:12:00:00"/g'

# For thermal model specs with an epoch built in
find . -name '*.json' | xargs perl -pi -e  's/"([12]\d\d\d:\d\d\d)"/"\1:12:00:00"/g'
```

#### pytest.ini

Modern pytest shows all warnings in the test logging by default. There are certain
warnings that show up which are benign and should be ignored with the following in `pytest.ini`.
```
[pytest]
filterwarnings =
    # See https://github.com/numpy/numpy/issues/11788 for why this is benign
    ignore:numpy.ufunc size changed:RuntimeWarning
    ignore:the imp module is deprecated in favour of importlib:DeprecationWarning
    ignore:parse functions are required to provide a named argument:PendingDeprecationWarning
```
Note that if there is a `pytest.ini` file then anything which was in `setup.cfg` is ignored. So check for that file and move any pytest-related config into `pytest.ini`.

#### Namespace packages

For namespace packages like Chandra.cmd_states, put something like below in at least one of the test modules.

```
# Check that this test file is in the same package as the imported Chandra.cmd_states.
# Due to subtleties with pytest test collection and native namespace pacakges,
# running `pytest Chandra/cmd_states` in the git repo will end up getting the installed
# Chandra.cmd_states not the local one.  Use `python setup.py test` instead.
assert Path(__file__).parent.parent == Path(Chandra.cmd_states.__file__).parent
```