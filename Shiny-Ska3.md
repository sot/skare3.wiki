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
conda create -n ska3-shiny -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny ska3-flight-latest ska3-core-latest
```

### Build process

#### Minimal build environment
```
conda create -n ska-builder setuptools_scm gitpython conda-build conda-verify jinja2 pyyaml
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
python ska_builder.py --tag shiny --repo-url https://github.com/sot/acis_thermal_check.git  acis_thermal_check
python ska_builder.py --tag shiny --repo-url https://github.com/sot/backstop_history.git  backstop_history
python ska_builder.py --tag shiny --repo-url https://github.com/sot/acisfp_check.git  acisfp_check

# Make a temporary environment using external package repos to solve for
# package configuration and download all necessary packages.
# Note that conda-forge contains a quaternion package, so channel order matters.
conda create -n shiny-tmp -c file://$PWD/builds -c defaults -c astropy -c sherpa -c conda-forge \
 ska3-flight-latest ska3-core-latest

# Get into the environment and upload all the packages to the upstream
# repository package provider.
conda activate shiny-tmp
python upload_packages.py --repo-dir=repo-shiny
conda index repo-shiny

# Fix local repodata files so dependencies match those in upstream repodata.json files
python fix_repodata.py repo-shiny

# Now create environment using only the uploaded packages.
# --override-channels is important to avoid accidentally getting defaults packages.
conda create -n ska3-shiny --override-channels \
  -c file://$PWD/repo-shiny ska3-flight-latest ska3-core-latest

# Put them up on the server.  Note that the output directory (shiny) along with the
# subdirs noarch, {win,osx,linux}-64 need to all exist already.
conda activate ska3-shiny
python upload_packages.py --user=aca --repo-dir=/proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny37 [--dry-run]

# As aca on kady
# Use any existing conda executable with a recent-enough version:
# conda >= 4.8 and conda-build >= 3.18
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/
/export/tom/miniconda37/bin/conda index shiny

cd ~/git/skare3
git checkout shiny
python fix_repodata.py /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny37
```

#### On linux (CentOS-7) and Windows-10
```
rm -rf builds
python ska_builder.py --tag shiny Chandra.Time xija
python ska_builder.py --tag master Ska.Numpy 
python ska_builder.py ska3-core ska3-core-latest ska3-perl

conda create -n shiny-tmp -c file://$PWD/builds -c defaults -c astropy -c sherpa -c conda-forge \
 -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
 ska3-flight-latest ska3-core-latest

conda activate shiny-tmp
python upload_packages.py repo-shiny
conda index repo-shiny
python fix_repodata.py repo-shiny

conda create -n ska3-shiny --override-channels \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
  ska3-flight-latest ska3-core-latest

# As aca on kady
# Use any existing conda executable with a recent-enough version:
# conda >= 4.8 and conda-build >= 3.18
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/
/export/tom/miniconda3/bin/conda index shiny

# Now try creating environment using only the uploaded packages
conda create -n shiny-tmp2 --override-channels \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
  ska3-flight-latest ska3-core-latest

# If that fails, do:
conda create -n shiny-tmp2 --override-channels \
 -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny -c defaults \
 ska3-flight-latest ska3-core-latest

# Upload a few more packages
conda activate shiny-tmp2
python upload_packages.py --user=aca --repo-dir=/proj/sot/ska/www/ASPECT_ICXC/ska3-conda/shiny [--dry-run]

```

#### Refresh web package repo on kady as aca
```
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/

# Use any existing conda executable with a recent-enough version:
# conda >= 4.8 and conda-build >= 3.18
/proj/sot/ska3/shiny/bin/conda build --version
conda index shiny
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
      conda=4.8.3 python=3.6.10 conda-build=3.18

conda install --override-channels -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
      ska3-flight-latest ska3-core-latest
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