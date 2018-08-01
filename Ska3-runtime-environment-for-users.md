
The Ska3 runtime environment consists of an integrated suite of Python-3 packages and
associated applications. The installation and update of these packages is done using the
[Anaconda Python distribution](https://www.anaconda.com/what-is-anaconda/) and the [Conda
package manager](https://conda.io/docs/). This allows simple installation on standalone
platforms such as linux or Mac laptops. Similar support for Windows is under
consideration.

## Installing Ska3 runtime environment

The process here is different depending on whether you are installing a standalone
environment (typically the case for a laptop or other non-production work) vs. a
production environment.  The latter is mostly aimed at the Ska maintainers for the purpose
of configured environments used in flight operations.

### Standalone

#### Installing conda

The basis for using and managing Ska3 is the [Conda package
manager](https://conda.io/docs/).  So this needs to be installed before anything
else can be done.  If you already have the conda package manager installed
then you can skip these steps and go to the [Create Ska3 environment](#create-ska3-environment) section.

The steps for creating a new Anaconda environment are as follows:

1. Do one of the following from the command line (depending on your OS):
```
curl -O https://repo.continuum.io/miniconda/Miniconda3-4.3.21-Linux-x86_64.sh
curl -O https://repo.continuum.io/miniconda/Miniconda3-4.3.21-MacOSX-x86_64.sh
```
(for GRETA, the miniconda installer has been sync'd into /proj/sot/ska3/conda-builds)

2. Open a terminal window and change to the downloads directory for your browser.

3. The installer is called something like `Miniconda-<version>-<OS>.sh`. Find it and then
   enter the following (without the `%`, which is used as the linux prompt in all these
   examples):

```
% bash Miniconda3-4.3.21-MacOSX-x86_64.sh  # Use the actual file name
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

#### Create Ska3 environment

If you have not already done this before, skip ahead and complete the steps in the
[Configuration setup](#configuration-setup-standalone-and-production) section.

Now you can finally create your new Ska3 environment as below:

```
% conda create --name ska3 ska3-flight
% source activate ska3
```

It's done and now you have a `ska3` environment!  The name `ska3` is not magic, and you
could have called it `my-ska` or whatever you want.  If you are on linux and want to run
starcheck as well, do:

```
% conda install ska3-perl
```

If you make a new shell window then you need to `source activate ska3` to get into Ska3
again.

### Setting up a New Production Environment

If reusing an previously-used environment directory, just move the old content.

Then, on GRETA first follow the steps in `Syncing conda builds to GRETA`.  Then follow the directions
above to install a miniconda environment, except the miniconda directory will be at the production
directory location / prefix, i.e. "/proj/sot/ska3/test" or "/proj/sot/ska3/flight".  Then install ska3-flight
and ska3_builder into the "root" conda environment with the following as the aca user (set the PATH to get into that conda environment if not already set):

```
% conda install ska3-flight ska3_builder
```

(It is useful to have the ska3_builder environment to guarantee the right version of the conda environment and to have access to "conda index").


As a non-privileged user, you can use the environment by sourcing into it:

```
% source ${prefix}/bin/ska_envs.sh
```

#### Syncing conda builds to GRETA

GRETA does not have the network accessibility to build the entire base conda
environment.  So we need to rsync the Ska packages and meta-packages to local disk
before doing a conda install (from GRETA):
```
% mkdir -p /proj/sot/ska3/conda-builds
% rsync -av aca@ccosmos:/proj/sot/ska/www/ASPECT_CXC/ska3-conda/ /proj/sot/ska3/conda-builds/
```

#### Updating core Linux packages for GRETA 

If you have made updates to the ska3-core package (or if this is the first build) we need to build an environment that includes everything needed from the conda "defaults" channel, to be able to grab those packages to copy to GRETA.  The steps below copy the conda pkgs out of their automatic-download-and-install location within the HEAD environment to a new disk area for use as a repo, then sync the repo over to GRETA.

From HEAD as the aca user (these are the directions for the first time this is done):
```
export PATH=/proj/sot/ska3/core/bin:$PATH # Use this "core" env for convenience on HEAD
conda install ska3-core ska3_builder
mkdir -p /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/
rsync -av --exclude "ska3*" /proj/sot/ska3/core/pkgs/*bz2 /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/
cd /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/ % the conda package seems to be a special case that needs
curl -O https://repo.continuum.io/pkgs/free/linux-64/conda-4.3.21-py36_0.tar.bz2 % to be fetched once manually
conda index /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/
mkdir -p /proj/sot/ska3/conda-builds/core-pkg-repo/noarch # make an empty noarch area if this hasn't been done
conda index /proj/sot/ska3/conda-builds/core-pkg-repo/noarch
```

From HEAD for updates just do:
```
export PATH=/proj/sot/ska3/core/bin:$PATH # Use this "core" env for convenience on HEAD
conda update ska3-core ska3_builder
rsync -av --exclude "ska3*" /proj/sot/ska3/core/pkgs/*bz2 /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/
conda index /proj/sot/ska3/conda-builds/core-pkg-repo/linux-64/
```

Then from GRETA (first time *or* updates):
```
rsync -av aca@ccosmos:/proj/sot/ska3/conda-builds/core-pkg-repo /proj/sot/ska3/conda-builds/
```

## Configuration setup (standalone and production)

To install and maintain Ska3 environments there is a one-time configuration setup that is
required.  This adds a channel URL to your conda configuration file `~/.condarc` so that
the Ska3 packages can be found and downloaded.  Do the following steps, which will set up
the Ska3 conda repository location, either from a protected location on the
`https://icxc.cfa.harvard.edu` server (you must be on the HEAD network or SI VPN or OCC
VPN) or as a local files on the GRETA network.

```
# -- For standalone or HEAD production --
% SKA3_CONDA_URL="https://icxc.cfa.harvard.edu/aspect/ska3-conda"
% conda config --append channels $SKA3_CONDA_URL
% chmod o-rwx ~/.condarc
```

For GRETA, set the SOT user to have a .condarc that is
```
binstar_upload: false
channels:
  - file://proj/sot/ska3/conda-builds/core-pkg-repo/
  - file://proj/sot/ska3/conda-builds/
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

## Ska data (TO BE REVISED)

To make full use of the Ska environment you need various package data, e.g.:

- Ska engineering archive
- Kadi databases
- Commanded states databases
- AGASC star catalog
- Telemetry database (MSIDs)

The very first thing to do is define the disk location where you want to store the Ska
data. Packages and applications in the Ska runtime environment use an environment variable
SKA to define the root directory of data and other shared resources. On the HEAD or GRETA
networks this root is the familiar /proj/sot/ska.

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

### Syncing data (TO BE REVISED)

For a machine not on the HEAD or GRETA networks you need to get at least a subset of the
data on your machine. This is done by means of a script called ska_sync that is installed
as part of Ska. This assume you have set the SKA environment variable and created a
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
chimchim (OCC) and edit accordingly. Likewise put in the corresonding user name:

```
# Host machine to supply Ska data (could also be chimchim but kadi works
# from OCC VPN just as well).
host: kadi.cfa.harvard.edu

# Remote host user name.  Default is local user name.
# user: name
```

Finally do the sync step:

```
% ska_sync
Loaded config from /Users/aldcroft/ska/ska_sync_config
```

COPY and PASTE the following at your terminal command line prompt:

```
  rsync -arzv --progress --size-only --files-from="/Users/aldcroft/ska/ska_sync_files" \
    aldcroft@kadi.cfa.harvard.edu:/proj/sot/ska/ "/Users/aldcroft/ska/"
```

As instructed copy and paste the rsync line, after which you will need to enter your
password. At this point it will sync the relevant Ska data files into your local Ska root.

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
