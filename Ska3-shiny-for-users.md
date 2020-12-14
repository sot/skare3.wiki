## Contents

1. [Overview](#overview)
1. [Installing Ska3-shiny runtime environment](#installing-ska3-shiny-runtime-environment)
1. [Testing Ska3](#testing-ska3)
1. [Community testing](#community-testing)
1. [Latest dev version of Ska3 packages](#latest-dev-version-of-ska3-packages)

## Overview

The Ska3 runtime environment consists of an integrated suite of Python-3 packages and
associated applications. The `shiny` distribution is a major update to Ska3 that includes:

- Python 3.6 => 3.8: many very useful new features ([What's New 3.7](https://docs.python.org/3/whatsnew/3.7.html), [What's New 3.8](https://docs.python.org/3/whatsnew/3.8.html)).  Highlights:
  - `dict` is now ordered by insertion order
  - [dataclasses](https://docs.python.org/3/library/dataclasses.html#module-dataclasses)
     - [A gentler way of classes in Python](https://realpython.com/python-data-classes/)
  - ["walrus" operator](https://docs.python.org/3/whatsnew/3.8.html#assignment-expressions)
  - [very handy debug print format](https://docs.python.org/3/whatsnew/3.8.html#f-strings-support-for-self-documenting-expressions-and-debugging)
   
- Latest release of every core dependency, often including several years of new development / bug fixes
  - `Numpy` 1.12 (Jan-2017) => 1.18: stricter in many ways for more reliable code but may cause breakage.
  - `Matplotlib` 2.0 (Jan-2017) => 3.2
     - we've noticed minor changes in required keyword args in some plotting ('normed' no longer a kwarg of plt.hist)
     - pylab.find is no longer supported (see np.flatnonzero as a replacement for most applications)
  - `Scipy` 0.19 (Mar-2017) => 1.5
  - `Astropy` 4.0.1 (hopefully 4.1 to be released soon)
    - https://docs.astropy.org/en/v4.0.1/whatsnew/4.0.html#whatsnew-4-0-time-ymdhms
    - https://docs.astropy.org/en/v4.0.1/whatsnew/4.0.html#whatsnew-4-0-table-new
    - https://docs.astropy.org/en/v4.0.1/whatsnew/4.0.html#improvements-to-performance-for-tables
    - https://docs.astropy.org/en/v3.1.2/whatsnew/3.1.html#whatsnew-3-1-table
    - https://docs.astropy.org/en/v3.1.2/whatsnew/3.1.html#improvements-and-new-features-in-time
- Adds [Jupyterlab](https://jupyterlab.readthedocs.io/en/stable/): next generation Jupyter notebook environment
  - See https://towardsdatascience.com/jupyter-lab-evolution-of-the-jupyter-notebook-5297cacde6b
- Update `Chandra.Time` 3.20 =>  4.0 with change that `2020:001` => `2020:001:00:00:00` instead of `2020:001:12:00:00`. This
  can break code (especially tests) that use the shorthand YYYY:DDD notation for dates.
- Includes `CxoTime` which is now ready for production use (planning tutorial next AoC)
- `Chandra.cmd_states` deprecated in favor of `kadi.commands.states`, `Ska.ParseCM` deprecated in favor of `parse_cm`.
```
FutureWarning: Ska.ParseCM is deprecated, use parse_cm instead
```
- Other new packages of note:
  - `acispy`: Enhanced Ska data collection and plotting [local guru: John Z].
  - `python-docx` and `docxtpl`: Python library for creating and updating Microsoft Word (.docx) files [local guru: John S].
  - `filelock`: Platform independent file lock that supports the with-statement.
  - `jira`: Python library to work with Jira APIs [local guru: Steve M].
  - `libarchive`: One-stop compressed archive creation and extraction (zip, tar, bz2, bstd) (https://github.com/dsoprea/PyEasyArchive)
  - `mpld3`: Make live browser or notebook plots using matplotlib (https://mpld3.github.io/)
  - `pandoc`: Universal document converter (https://pandoc.org/) [local guru: Misty]
  - `pycosat`: SAT solver for computer geeks.
  - `ruamel_yaml`: Newer YAML interface with support for YAML 1.2 (https://yaml.readthedocs.io/en/latest/overview.html).
  - `snappy`: Fast compression library from Google.

- Other updated packages of note:
  - `conda` 4.8.3: not compatible with previous Ska3 conda (4.3) or any conda < 4.7
  - `pytest` 5.4.3: much improved and stricter than previous pytest 3.2.1; shows warnings by default.

In addition to distributions built for linux (CentOS-7+) and MacOSX (Catalina), `shiny` adds a fully-functional
and tested binary conda distribution for Windows 10. This will be the basis for FOT MATLAB tools in a future release.

## Installing Ska3-shiny runtime environment

**Note**: if you want to use ska3-shiny on the HEAD network or GRETA computational machines (chimchim or cheru) then it is already installed. Just do:
```
# Put this in your .cshrc or .bashrc
alias ska3-shiny  'source /proj/sot/ska3/shiny/bin/ska_envs.csh; set prompt="ska3-shiny-$prompt:q"'  # csh or tcsh
alias ska3-shiny='source /proj/sot/ska3/shiny/bin/ska_envs.sh; export PS1="ska3-shiny-$PS1"'  # bash

# Type this in a new window
ska3-shiny
```

### Installing conda on linux CentOS-7+, MacOSX, or Windows 10

The basis for installing, managing, and using Ska3 is the [Conda package
manager](https://conda.io/docs/) and this needs to be installed before anything
else can be done.  If you already have the conda package manager installed
with version 4.8 or higher (`conda --version`), then you can skip these steps and go to the 
[Create Ska3 environment](#create-ska3-environment) section.

**Important note about older conda**

If you have installed standalone Ska3 previously and have an version of conda older than 4.8, this is
not compatible with ska3-shiny. See [Installing Ska3 flight distribution with conda 4.8](#installing-ska3-flight-distribution-with-conda-48).

**The steps for creating a new conda environment are as follows:**

1. Get one of the following files by URL:
```
https://repo.continuum.io/miniconda/Miniconda3-py38_4.8.3-Linux-x86_64.sh
https://repo.continuum.io/miniconda/Miniconda3-py38_4.8.3-MacOSX-x86_64.sh
https://repo.continuum.io/miniconda/Miniconda3-py38_4.8.3-Windows-x86_64.exe
```

**For Windows** follow the instructions for [Installing on Windows](https://docs.conda.io/projects/conda/en/latest/user-guide/install/windows.html) or consult your local Windows expert.

**For linux and MacOSX** proceed with the following steps.

2. Open a terminal window and change to the downloads directory for your browser.

3. The installer is called something like `Miniconda--py38_4.8.3-<OS>.sh`. Find it and then
   enter the following (without the `%`, which is used as the linux prompt in all these
   examples):

```
% bash Miniconda3-py38_4.8.3-MacOSX-x86_64.sh  
```

4. Hit ENTER, then agree to the license terms, and finally specify the installation
   directory. This will be created by the installer and needs to be a directory that
   doesn t currently exist. A fine choice is the default of `~/miniconda3` (which is what
   is assumed for the rest of the installation), but you may want to install to a
   different directory depending on the details of your system.

5. At the end it asks about updating your `.bashrc` or `.bash-profile` or `.cshrc` file.
   We recommend accepting (say yes).

6. Now create a new terminal window. 

This gives you a minimal working Python along with the package manager utility conda.  Check
hat this is working by doing:

```
% which python
--> shows the expected path, e.g. $HOME/miniconda3/bin/python
```

### Create Ska3-shiny environment

Now you can install all the Ska3 packages and required dependencies to an environment 
named `ska3-shiny` by copy-pasting this long command:
```
% conda create -n ska3-shiny ska3-flight --override-channels -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny
```
On linux and MacOSX you can optionally install `ska3-perl` as well. This is mostly for aspect-specific apps like starcheck.

After you see the list of packages, accept, and see that the install finished.  Then you
can get into the Ska3-shiny environment
```
% conda activate ska3-shiny
```
It's done and now you have a `ska3-shiny` environment!  The name `ska3-shiny` is not magic, and you
could have called it `my-ska` or whatever you want.  


If you make a new shell window then you need to `conda activate ska3-shiny` to get into Ska3-shiny
again.

## Testing Ska3-shiny

Congratulations, you should now have all the Ska3 packages installed!

As a quick smoke test that things are working, confirm that the following works and makes a line plot:

```
% ipython --matplotlib
>>> import matplotlib.pyplot as plt
>>> from cxotime import CxoTime
>>>
>>> plt.plot([1, 2])
>>> CxoTime(100).date
'1998:001:00:00:36.816'
```

To use Ska3 you need the appropriate Ska data installed on your machine. See [Installing Ska data](https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-users#ska-data) for instructions and details.

Once the data are available you can copy/paste the following block of commands to run
all available Ska3 package unit tests. Some of the tests will be skipped if certain
resources are not available, this is OK.

```
python -c "import acis_taco; acis_taco.test()"
python -c "import agasc; agasc.test()"
python -c "import annie; annie.test()"
python -c "import Chandra.cmd_states; Chandra.cmd_states.test()"
python -c "import Chandra.Maneuver; Chandra.Maneuver.test()"
python -c "import Chandra.Time; Chandra.Time.test()"
python -c "import chandra_aca; chandra_aca.test()"
python -c "import cxotime; cxotime.test()"
python -c "import kadi; kadi.test()"
python -c "import maude; maude.test()"
python -c "import mica; mica.test()"
python -c "import parse_cm; parse_cm.test()"
python -c "import proseco; proseco.test()"
python -c "import pyyaks; pyyaks.test()"
python -c "import Quaternion; Quaternion.test()"
python -c "import Ska.DBI; Ska.DBI.test()"
python -c "import Ska.engarchive; Ska.engarchive.test()"
python -c "import Ska.ftp; Ska.ftp.test()"
python -c "import Ska.Numpy; Ska.Numpy.test()"
python -c "import Ska.Shell; Ska.Shell.test()"
python -c "import Ska.tdb; Ska.tdb.test()"
python -c "import sparkles; sparkles.test()"
python -c "import xija; xija.test()"
```

If you scroll up through the outputs there should not be any errors. Warnings are generally OK.

## Community testing

The Ska3 shiny distribution is passing all unit tests and regression tests. This means that the environment should mostly just work without major problems. 

However, because of the major core package updates we need to have members of the community doing three things:

- Carefully testing all flight critical code that uses Ska3 and documenting your test results.
- Using Ska3 shiny for day to day analysis work and taking note (and reporting) anything unexpected. For myself, I changed my usual "ska3" alias to bring up ska3-shiny instead.
- Have fun exploring all the new features and let us know what you found at a DAWG.

Prior to promotion of Ska3-shiny for flight operations, there will be a formal test results review that covers operational use of Ska3 (with the exception of MATLAB tools, which is handled separately). Please see [[Ska3 shiny testing | ska3-shiny-testing]].

If you have any questions or find the instructions on how to use Ska3 shiny unclear, please let us know and you will get help.  Send email to aca@cfa.harvard.edu or go on Slack.

## Latest dev version of Ska3 packages

Users that want to work in an environment that contains the latest development version
of all Ska3 packages can do so as follows. This takes advantage of a distribution channel 
named `masters` that has the latest conda build for the master branch of all Ska3 packages.

### Installing

The command below will select packages from `masters` where the version is greater than
the release version.

```
# Mac / linux (note: ska3-perl-latest is optional)
conda create -n ska3-dev --override-channels \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/masters \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny \
  ska3-core-latest ska3-flight-latest ska3-perl-latest

# Windows
conda create -n ska3-dev --override-channels `
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/masters `
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny `
  ska3-core-latest ska3-flight-latest
```

### Updating a single package with conda

For a Ska3-dev environment you can easily update a single Ska3 package. For instance if
you wanted to revert to version 3.1.0 of `dea_check` (since master of `dea_check` is ahead of that),
you would do the following:
```
conda install -c $ska3conda/shiny --override-channels dea_check=3.1.0
```
The commands below to update all packages to the latest would undo this.

Getting a bit braver, if you wanted to install numpy 1.19 then this would work:
```
conda install --override-channels \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/shiny -c defaults \
  numpy=1.19
```

### Updating a single package with pip

If you have your own development version of a package and you want to install it
into your dev environment, this is easily done with `pip`:

```
pip install .
```

This will override the existing conda package (if it exists). Doing a `conda list`
will now show the package as being pip-installed and will show the appropriate
dev version.

### Updating all packages to the latest masters

You can update to the latest version in the master branch for all Ska3 packages
with the following:

```
# Mac / linux
conda update --update-deps --override-channels \
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/masters \
  ska3-flight-latest

# Windows
conda create -n ska3-dev --override-channels `
  -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/masters `
  ska3-flight-latest
```


