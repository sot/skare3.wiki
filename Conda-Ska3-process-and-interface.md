# Conda Ska3 process and interface (DRAFT)

This document provides a desired interface and outlines the process for installing and maintaining Ska3 environments and the associated packages.  There are two key scenarios covered:

- **Production** Ska3
environment on Linux, assuming installation of a fresh conda Python3 base.  This
assumes existence of a few package tarballs in `/proj/sot/ska/pkgs`.
- **Standalone** Ska3 environment on Linux or MacOSX in an existing conda installation for
analysis or test work. This option is generally more convenient
because one can change Python environment (`source activate ...`) without fiddling 
with the PATH.  It assumes that you already have a base conda Python3 environment
in your path.

## Install process for a Ska3 environment

### Production (HEAD linux)

To use Ska for analysis and processing we may need static package files and data files 
in `$SKA/data`.  For a production environment we also need files in `$SKA/bin`, `$SKA/share`,
`$SKA/lib` and `$SKA/include`.  Eventually, all of these except for `$SKA/data` should become 
unnecessary.

The current method for setting this up is via a `Makefile` (generated from `Makefile.in`)
in the `skare` git repo.  For now we will stay with this infrastructure.  
```
cd ~/git/skare3
git checkout master
git pull origin
prefix=<ska_root_path>
./configure --prefix=$prefix
make anaconda64 basedirs

source ${prefix}/bin/ska_envs.sh
```

Next there is a one-time step to add the ska3-conda channel URL:
```
conda config --add channels http://cxc.cfa.harvard.edu/mta/ASPECT/ska3-conda
```

Now install Python and Perl packages:
```
conda install ska3-flight
conda install ska3-perl
conda install starcheck
```

### Production (GRETA linux)

GRETA does not have the network accessibility to build the entire base conda
environment.  In this case the first step is to rsync an existing production
environment from the corresponding HEAD installation:
```
Detailed steps to be specified.  Usual issues with out-of-arch files etc.
```

Assuming that GRETA does not have network access to `https://icxc.cfa.harvard.edu`
then rsync the Ska packages and meta-packages:
```
mkdir -p /proj/sot/ska3/conda-builds
rsync -av aca@kadi:/proj/sot/ska/www/ASPECT/ska3-conda/ /proj/sot/ska3/conda-builds/
```
Next there is a one-time step to add the ska3-conda channel file:
```
conda config --add channels file:///proj/sot/ska3/conda-builds/
```

### Standalone

Start with a one-time step to add the ska3-conda channel URL:
```
conda config --add channels http://cxc.cfa.harvard.edu/mta/ASPECT/ska3-conda
```

Then create a new environment with the "stable" version of Python packages.  The stable branch is
considered to be well-tested and functioning software, but not necessarily flight approved.  Other
options are `ska3-flight` and `ska3-matlab`.
```
conda create -n ska3 ska3-stable
source activate ska3
```

See also http://cxc.harvard.edu/mta/ASPECT/tool_doc/skare/conda.html for useful information
about standalone Ska.  The `ska_sync` script is a good idea that needs work.

## Creating and maintaining conda package builds

### Package update, testing and control process

Prior to making a release, the update needs to be developed, tested (which
may including integration testing), reviewed and approved.  This process
will be described in more detail elsewhere.

### GitHub process

The next step in building a package is to have that package available on 
GitHub with the desired release tagged with a version specifier like `3.5.2`
or `3.5.2rc1` (for testing).
If there has been an update, this must be approved by the relevant controlling
authority, merged to master, and tagged on GitHub.

### Building locally

The underlying packages that comprise the ska3 environment are built using the
`ska3_builder` package, which is available via the ska3-conda channel.  To build
packages make a new conda environment (starting from a non-production base conda)::
```
# NOTE: for linux production builds do this as the "aca" user on "kadi" (TBR)
conda create -n ska3-build ska3_builder
conda install conda-build gitpython pyyaml git # Or dependencies of ska3_builder?
                                                 # Should at least match numpy and python versions of target systems 
source activate ska3-build
```

First set the output build directory:
```
export build_root=/proj/sot/ska3/conda-builds  # As ACA for production
 OR
export build_root=~/ska3-conda-builds  # In user home dir
```
Then do the build:
```
ska3_builder --build-root=${build_root} <package>
```
By default the latest tag (sorted by commit date, not tag date) is built.
To build a specific tag, specify that with the `--tag=<tag>` option.

In order to build all available packages at once, just omit the `<package>`:
```
ska3_builder --build-root=${build_root}
```
This will clone each repo if needed from GitHub or fetch updates, 
check out at the desired tag, and build the package using the conda build recipe.

The cloned repos are in `${build_root}/srcs` and the builds are in 
`${build_root}/builds`.

You can then install the new built package into a non-production environment
using:
```
conda install -c file://${build_prefix}/builds <package>
```
Assuming you have built everything, then you can use the meta-package names
shown earlier like `ska3-flight`.

### Updating the `ska3-conda` channel

The `ska3-conda` channel is a non-public channel that is served
on the `icxc` web server and can be accessed via a typical conda channel URL spec.

The channel URL is `https://icxc.cfa.harvard.edu/mta/ASPECT/ska3-conda` (TBR),
corresponding to a file directory of `/proj/sot/ska/www/ASPECT/ska3-conda` (TBR).

#### Linux

For production linux builds, do the following (still as user `aca` on `kadi`):
```
# Get into ska3-builder environment if not already there

rsync -av ${build_prefix}/builds/linux-64/ \
          /proj/sot/ska/www/ASPECT/ska3-conda/linux-64/
conda index /proj/sot/ska/www/ASPECT/ska3-conda/linux-64/
```

#### MacOSX

For production MacOSX builds, do the following.  Ideally we will identify a way to do this on one particular machine.
```
# Get into ska3-builder environment if not already there

rsync -av ${build_prefix}/builds/osx-64/ \
          aca@kadi:/proj/sot/ska/www/ASPECT/ska3-conda/osx-64/
ssh aca@kadi
conda index /proj/sot/ska/www/ASPECT/ska3-conda/osx-64/
```

## Package update process

### GRETA syncing (if required)
On the GRETA network, if there is no access to `icxc` then it will be necessary
to sync the conda packages to a local repository.  Note that this syncs from the
web-accessible directory (not the original build directories) in order to exactly
replicate what happens using the normal `https://icxc` URL.
```
rsync -av aca@kadi:/proj/sot/ska/www/ASPECT/ska3-conda/ /proj/sot/ska3/conda-builds/
```

### Update
Ideally, the actual update process should be very straightforward:
```
# Get into the relevant environment as a user with required permissions
# (i.e. "aca" for production Ska3 environments, user otherwise)
conda update ska3-flight  # or ska3-matlab or <package_name>
```
This is predicated on `conda` doing the expected update to bring the
environment in sync with the updated `ska3-flight` meta-package.