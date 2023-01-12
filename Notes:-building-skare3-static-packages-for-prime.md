# OSX

In a "base" conda environment.  I first made a fresh builder environment

```
% conda create -n ska-builder-prime setuptools_scm gitpython conda-build conda-verify jinja2 pyyaml python=3.10.8 -c conda-forge
% conda activate ska-builder-prime
```

And from the builder environment built the packages

```
(ska-builder-prime) spark:~ jean$ cd ~/git/skare3-static
(ska-builder-prime) spark:skare3-static jean$ git checkout prime
(ska-builder-prime) spark:skare3-static jean$ python build.py
```

I then copied these built packages into the CXC prime conda channel (osx-64 directory) and indexed
```
perl-app-cpanminus-1.7044-pl5262_1.tar.bz2
perl-core-deps-0.3.1-pl5262h75233e6_0.tar.bz2
perl-io-tty-1.12-pl5262h75233e6_0.tar.bz2
perl-ska-classic-0.6-pl5262_1.tar.bz2
```


# Linux

In a "base" conda environment.  I first made a fresh builder environment

```
% conda create -n ska-builder-prime setuptools_scm gitpython conda-build conda-verify jinja2 pyyaml python=3.10.8 -c conda-forge
% conda activate ska-builder-prime
```

And from the builder environment built the packages (but build them "all" for linux)

```
% cd ~/git/skare3-static
% git checkout prime
% python build.py all
```

I then copied these built packages into the CXC prime conda channel (linux-64 directory) and indexed
```
perl-app-cpanminus-1.7044-pl5262_1.tar.bz2
perl-app-env-ascds-0.04-pl5262_1.tar.bz2
perl-chandra-time-0.9.2-pl5262h2bc3f7f_1.tar.bz2
perl-core-deps-0.3.1-pl5262h3fd9d12_0.tar.bz2
perl-cxc-sysarch-1.00-pl5262_1.tar.bz2
perl-dbd-sybase-1.15-pl5262h9bf148f_1.tar.bz2
perl-extended-deps-0.3.1-pl5262h3fd9d12_0.tar.bz2
perl-io-tty-1.12-pl5262h3fd9d12_0.tar.bz2
perl-ska-agasc-3.5.0-pl5262_2.tar.bz2
perl-ska-classic-0.6-pl5262_1.tar.bz2
perl-ska-convert-4.3-pl5262_2.tar.bz2
perl-ska-web-4.0-pl5262_1.tar.bz2
perl-tk-804.035-pl5262h3fd9d12_1.tar.bz2
xtime-1.2.2-h2bc3f7f_1.tar.bz2
```





