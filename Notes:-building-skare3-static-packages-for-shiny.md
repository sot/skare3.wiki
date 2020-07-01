# Linux

On Linux, I didn't have success using the 'perl' 5.26.2 packages from the defaults channel to build and install other perl packages.  Noted [here.](https://github.com/sot/skare3/issues/384) Instead, I used the [perl 5.26.2 package](https://conda.anaconda.org/conda-forge/linux-64/perl-5.26.2-h516909a_1006.tar.bz2) fetched manually from conda-forge.  This is installed in the skare3-conda/shiny repository.


# OSX
To build the skare3-static packages for the shiny release on an OSX Catalina machine, there are presently some manual steps:

1. get a copy of the MacOS SDK per [Anaconda compiler notes](https://docs.conda.io/projects/conda-build/en/latest/resources/compiler-tools.html#macos-sdk)
   1. I used the MacOSX10.9.sdk
   1. I just tried to follow the directions here but am not entirely sure this SDK is used/respected.
1. put the SDK in the path that matches the conda_build_config.yaml path (or update path in those files in xtime, perl-core-deps, and perl-chandra-time recipe directories)

