The Ska3 runtime environment consists of an integrated suite of Python-3 packages and
associated applications. The installation and update of these packages is done using the
[Anaconda Python distribution](https://www.anaconda.com/what-is-anaconda/) and the [Conda
package manager](https://conda.io/docs/). This allows simple installation on linux CentOS-7+, 
MacOSX, and Windows 10.

1. [Installing Ska3-shiny runtime environment](#installing-ska3-runtime-environment)
1. [Testing Ska3](#testing-ska3)

**Power users note**: on the HEAD linux network there can be a substantial improvement in package import
times if you install and maintain your own Ska3 installation on a local disk.  The production
installation on `/proj/sot/ska3/shiny` is served via a remote NetApp which can be quite slow.

## Installing Ska3-shiny runtime environment

**Note**: if you want to use ska3-shiny on the HEAD or GRETA computational machines (chimchim81 or cheru) then it is already installed. Just do:
```
source /proj/sot/ska3/shiny/bin/ska_envs.csh  # or ska_envs.sh for bash users
```

### Installing conda

The basis for using and managing Ska3 is the [Conda package
manager](https://conda.io/docs/) and this needs to be installed before anything
else can be done.  If you already have the conda package manager installed
with version 4.8 or higher (`conda --version`), then you can skip these steps and go to the 
[Create Ska3 environment](#create-ska3-environment) section.

**Important note about older conda**

If you have installed standalone Ska3 previously and have an version of conda older than 4.8, this is
not compatible with ska3-shiny. To deal
with this you will need to reinstall ska3-flight using conda 4.8 as follows:
```
conda create -n ska3 -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/flight ska3-flight
```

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

5. At the end it asks about updating your `.bashrc` or `.bash-profile` file.  If you
   mostly use Python for Chandra work and want to make things easy, then say `yes`.

6. Now create a new terminal window.  If you answered `no` above about updating your bash
   configuration file then you need to do one of the following:

```
# FOR csh / tcsh
% set path=(${HOME}/miniconda3 $path)
% rehash

# For bash
% export PATH=$HOME/miniconda3:$PATH
% hash -r
```

7. This gives you a minimal working Python along with the package manager utility conda.  Check
   that this is working by doing:

```
% which python
--> shows the expected path, e.g. $HOME/miniconda3/bin/python
```

### Configuration setup

To install and maintain Ska3 environments there is a one-time configuration setup that is
required.  This adds an environment variable `ska3conda` to your bash or csh environment
to facilitate access to the Ska3 conda package repository via the `https://icxc.cfa.harvard.edu` 
server. To access this you must be on the HEAD network or SI VPN or OCC VPN.

Add the following line to your bash or csh / tcsh initialization script (typically
`~/.bash_profile` or `~/.bashrc` or `~/.cshrc`):
```
# FOR csh / tcsh
setenv ska3conda https://icxc.cfa.harvard.edu/aspect/ska3-conda

# For bash
export ska3conda=https://icxc.cfa.harvard.edu/aspect/ska3-conda
```

With this in place, all `conda` commands where you need access to the Ska3 conda
package repository should be done with `conda <cmd> --channel $ska3conda ..`.

As an alternative you can put the `https://icxc.cfa.harvard.edu/aspect/ska3-conda`
URL into your `.condarc` channels list.  The downside here is that this applies
globally (whether or not you are in a Ska3 environment), and `conda` can hang unexpectedly
on that URL if `https://icxc` is not accessible.

### Alternative setup for the most flight-like environment

Note that if your goal is to make a Ska3 environment on CentOS5, 6 or 7 that is identical to the official /proj/sot/ska3/flight environment, that is only guaranteed at this time by explicitly setting your `.condarc` to be just the ska3-conda repositories (nothing from continuum or conda-forge etc).

```
channels:
  - https://icxc.cfa.harvard.edu/aspect/ska3-conda/
  - https://icxc.cfa.harvard.edu/aspect/ska3-conda/core-pkg-repo/
```

If using this method with the explicit list of repositories in `.condarc., the `--channel $ska3conda` or `-c $ska3conda` would be omitted from the `conda create` commands below.

### Create Ska3 environment

Now you can install all the Ska3 packages and required dependencies to an environment 
named `ska3`:
```
conda create --channel $ska3conda --channel $ska3conda/core-pkg-repo --name ska3 ska3-flight 
```
You could also use the short-form command line arguments:
```
% conda create -c $ska3conda -c $ska3conda/core-pkg-repo -n ska3 ska3-flight
```
After you see the list of packages, accept, and see that the install finished.  Then you
can get into the Ska3 environment (activate only works with bash at this time, so you'll need to be in that shell to use this method):
```
% source activate ska3
```
It's done and now you have a `ska3` environment!  The name `ska3` is not magic, and you
could have called it `my-ska` or whatever you want.  

If you make a new shell window then you need to `source activate ska3` to get into Ska3
again.

### Addendum for tcsh users

tcsh is not supported as a shell for working with the ska3 conda environment.  `activate` does not work to switch into the environment and `conda list` and `conda install` may try to list and install into the root environment instead of the ska3 env that has been created.

For some limited and unsupported functionality, tcsh users may just add the ska3 conda env appropriately in PATH and the SKA environment variable needs to be set (see the Ska data section below for actually getting ska data into the SKA/data directory).

```
% setenv PATH ${HOME}/miniconda3/envs/ska3/bin:${PATH}
% setenv SKA ${HOME}/ska
```


## Testing Ska3

Congratulations, you should now have all the Ska3 packages installed!

As a quick smoke test that things are working, confirm that the following works and makes a line plot:

```
% ipython --matplotlib
>>> import matplotlib.pyplot as plt
>>> from Chandra.Time import DateTime
>>> import ska_path
>>>
>>> plt.plot([1, 2])
>>> DateTime(100).date
'1998:001:00:00:36.816'
```

## Ska data

To make full use of the Ska environment you need various package data, e.g.:

- Ska engineering archive
- Kadi databases
- Commanded states databases
- AGASC star catalog
- Telemetry database (MSIDs)

The very first thing to do is define the disk location where you want to store the Ska
data. Packages and applications in the Ska runtime environment use an environment variable
SKA to define the root directory of data and other shared resources. On the HEAD or GRETA
networks this root is the familiar /proj/sot/ska3/flight.

For a machine (e.g. your laptop) not on the HEAD or GRETA networks you need to make a
directory that will hold the Ska data. A reasonable choice is putting this in a ska
directory in your home directory:

```
% mkdir ~/ska
% setenv SKA ${HOME}/ska  # csh / tcsh
% export SKA=${HOME}/ska  # bash
```

If you have made a local Ska environment on a machine on the HEAD or GRETA networks, you
can just set the SKA environment variable to point at the existing root:

```
% setenv SKA /proj/sot/ska  # csh / tcsh
% export SKA=/proj/sot/ska  # bash
```

### Syncing data

For a machine not on the HEAD or GRETA networks you need to get at least a subset of the
data on your machine. FOT users may want to start up MATLAB which will run a task to update the Ska data used by those tools.  Other users or FOT users with different data needs will use a script called ska_sync that is installed as part of Ska. This assume you have set the SKA environment variable and created a
directory as shown above.

The first thing is to try running it and getting the online help:

```
% ska_sync --help
usage: ska_sync [-h] [--user USER] [--install] [--force]

Synchronize data files for Ska runtime environment

Arguments
=========

optional arguments:
  -h, --help   show this help message and exit
  --user USER  User name for remote host
  --install    Install sync config file in default location
  --force      Force overwrite of sync config file
```

Next you need to install a copy of the template configuration file into your Ska root
directory. This will let you customize which data you want and how to get it. This
installation is done with:

```
% echo $SKA  # Check the SKA root directory
/Users/aldcroft/ska

% ska_sync --install
Wrote ska sync config file to /Users/aldcroft/ska/ska_sync_config
```

Now you need to edit the file it just created and set the remote host for getting data and
the remote host user name. Choose either kadi.cfa.harvard.edu (HEAD) or the IP address for
cheru (OCC) and edit accordingly. Likewise put in the corresponding user name:

```
# Host machine to supply Ska data (could also be chimchim but kadi works
# from OCC VPN just as well).
host: kadi.cfa.harvard.edu

# Remote host user name.  Default is local user name.
# user: name
```

If you want Ska engineering archive access then following the instructions in
[Syncing Ska engineering archive data](#syncing-ska-engineering-archive-data)

Finally do the sync step:

```
% ska_sync
Loaded config from /Users/aldcroft/ska/ska_sync_config
```
This prints something like below:
```
COPY and PASTE the following at your terminal command line prompt:

  rsync -arzv --progress --size-only --files-from="/Users/aldcroft/ska/ska_sync_files" \
    aldcroft@kadi.cfa.harvard.edu:/proj/sot/ska/ "/Users/aldcroft/ska/"
```

As instructed copy and paste the rsync line, after which you will need to enter your
password. At this point it will sync the relevant Ska data files into your local Ska root.

**NOTE for Windows users (but not on FOT laptops)**: one possibility for running the `rsync`
command is to use Windows Subsystem for Linux. This has been successfully demonstrated
for a standalone Windows machine.

As long as you don t change your config file, you can just re-run that same command to
re-sync as needed.

To test that the data are really there make sure you can reproduce the following:

```
% ipython --matplotlib
>>> from Ska.tdb import msids
>>> msids.find('tephin')
[<MsidView msid="TEPHIN" technical_name="EPHIN SENSOR HOUSING TEMP">]

>>> from kadi import events
>>> events.normal_suns.filter('2014:001')
<NormalSun: start=2014:207:07:04:09.331 dur=65207>

>>> from Chandra.cmd_states import fetch_states
>>> fetch_states('2011:100', '2011:101', vals=['obsid'])
    ...
    SOME WARNINGS WHICH ARE OK and will get patched up later
    ...
[ ('2011:100:11:53:12.378', '2011:101:00:26:01.434', 418823658.562, 418868827.618, 13255)
  ('2011:101:00:26:01.434', '2011:102:13:39:07.421', 418868827.618, 419002813.605, 12878)]
```

#### Syncing Ska engineering archive data

Syncing Ska engineering data to your standalone installation (laptop) is feasible.  Circa
mid-2019, the archive about 170 Gb.  Copying the entire archive over VPN network will
take a while, but it has been done.

Keeping the archive up to date should be done using `cheta_sync`, which is documented
in the [Cheta telemetry archive tutorial](https://github.com/sot/eng_archive/wiki/Tutorial:-install-and-maintain-cheta-telemetry-archive).

### Mission planning backstop and OR-lists

```
rsync -av --prune-empty-dirs --exclude='/*/*/*/' --include='*/' \
 --include='???????/ofls?/*.backstop' --include='???????/ofls?/*.or' --exclude='*' \
 kady:/data/mpcrit1/mplogs/2019/ $SKA/data/mpcrit1/mplogs/2019/
```

## Maintaining Ska3 runtime environment

Maintaining your environment is straightforward.  When there is a new release (or
just periodically) do:
```
% conda update -c $ska3conda ska3-flight
```
