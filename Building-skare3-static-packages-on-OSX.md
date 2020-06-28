To build the skare3-static packages for the shiny release on an OSX Catalina machine, there are presently some manual steps:

1. get a copy of the MacOS SDK per [Anaconda compiler notes](https://docs.conda.io/projects/conda-build/en/latest/resources/compiler-tools.html#macos-sdk)
   1. I used the MacOSX10.9.sdk
   1. I just tried to follow the directions here but am not entirely sure this SDK is used/respected.
1. put the SDK in the path that matches the conda_build_config.yaml path (or update path in those files in xtime, perl-core-deps, and perl-chandra-time recipe directories)
1. get the src tarball for each package you want to build
1. update the path in the meta.yaml for each recipe to point to the local package you just fetched (instead of file:///proj/sot/ska/pkgs/<pkg>)
