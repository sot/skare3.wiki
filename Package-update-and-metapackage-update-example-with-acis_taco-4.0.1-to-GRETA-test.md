# Example with an update to the acis_taco package

And update to the acis_taco package with an accompanying update to the ska3-matlab metapackage.
This example assumes that the acis_taco package has been tagged (it has) and that the ska3-matlab metapackage update is ready-to-go in a PR.

acis_taco is a architecture-specific package.  This can be determined by looking at the recipe which has no "noarch: python" in the build section:

https://github.com/sot/skare3/blob/master/pkg_defs/acis_taco/meta.yaml

or this can be determined by reviewing the packages already in an architecture-specific folder in the repo

```
ls /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/linux-64
```

The architecture-specific package must be built an all required platforms.  Since this is for matlab, we will build on linux32, linux64, and osx.

Login
```
fido: ssh aca@quango
```
Setup and build package
```
bash
export PATH=/export/aca/miniconda3/bin:$PATH
cd ~/git/skare3
git checkout master
git fetch origin
git merge --ff origin/master
python ska_builder.py --build-root /export/aca/build_root/ acis_taco
```

See some outputs
```
Cloning or updating source source acis_taco.
Updated repo in /export/aca/build_root/src/acis_taco
Auto-checked out at 4.0.1 NOT AT tip of master
Building package acis_taco.
...
# Automatic uploading is disabled
# If you want to upload package(s) to anaconda.org later, type:

anaconda upload /export/aca/build_root/builds/linux-32/acis_taco-4.0.1-py36_0.tar.bz2
...
```

Rsync the package into the ICXC ska3-conda repository
```
rsync -v /export/aca/build_root/builds/linux-32/acis_taco-4.0.1-py36_0.tar.bz2 \
   /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/linux-32/
```

Update the linux-32 repo index
```
bash-3.2$ conda index /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/linux-32/
updating: acis_taco-4.0.1-py36_0.tar.bz2
```

Repeat on linux 64 
```
fido: ssh aca@presto
```

(the build dir and conda installation dirs should be reinstalled to match on presto an quango at some point, right now they are similar but different).
```
bash
export PATH=/export/aca/ska3/bin:$PATH
cd ~/git/skare3
git fetch origin
git merge --ff origin/master
python ska_builder.py --build-root /export/aca/skare3/ acis_taco
```

Output
```
...
# Automatic uploading is disabled
# If you want to upload package(s) to anaconda.org later, type:

anaconda upload /export/aca/skare3/builds/linux-64/acis_taco-4.0.1-py36_0.tar.bz2
...
```

Rsync and index
```
rsync -v /export/aca/skare3/builds/linux-64/acis_taco-4.0.1-py36_0.tar.bz2 \
  /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/linux-64/
conda index /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/linux-64/
```

Repeat on osx-64
```
ssh aca@zero
```

Build
```
cd ~/git/skare3
git checkout master
git fetch origin
git merge --ff origin/master
python ska_builder.py acis_taco
```

Outputs
```
...
# Automatic uploading is disabled
# If you want to upload package(s) to anaconda.org later, type:

anaconda upload /Users/aca/git/skare3/builds/osx-64/acis_taco-4.0.1-py36_0.tar.bz2
...
```

We can't rsync from console on zero to HEAD in one step, but can rsync from a HEAD machine, so back on aca@presto:

```
ssh aca@presto
bash
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/osx-64/
rsync -v aca@zero:/Users/aca/git/skare3/builds/osx-64/acis_taco-4.0.1-py36_0.tar.bz2 .
export PATH=/export/aca/ska3/bin:$PATH
conda index /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/osx-64/
```

And while on presto might as well build the ska3-matlab metapackage
```
cd ~/git/skare3
git checkout acis_taco_4.0.1 # or whatever branch the right-versioned metapackage is in
python ska_builder.py --build-root /export/aca/skare3/ ska3-matlab # or no argument to have it check all
```

Output includes
```
 Automatic uploading is disabled
# If you want to upload package(s) to anaconda.org later, type:

anaconda upload /export/aca/skare3/builds/noarch/ska3-matlab-2019.01.10-0.tar.bz2

# To have conda build upload to anaconda.org automatically, use
# $ conda config --set anaconda_upload yes
```

Rsync and index (this one is getting installed into the non-test repo.
```
rsync -v /export/aca/skare3/builds/noarch/ska3-matlab-2019.01.10-0.tar.bz2 \
   /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/noarch/
conda index /proj/sot/ska/www/ASPECT_ICXC/ska3-conda/noarch/
```

Then on GRETA for install.  I do the installs from chimchim even for the 32bit architecture areas.  The conda utility itself doesn't seem to have a problem with this.

```
ssh to chimchim
```

```
source /proj/sot/ska3/matlab32/test/bin/ska_envs.csh
conda update ska3-matlab
```
Output
```
Fetching package metadata .......
Solving package specifications: .
Package plan for installation in environment /proj/sot/ska3/matlab32/test:
The following packages will be UPDATED:

    acis_taco:   4.0-py36_0   https://icxc.harvard.edu/aspect/ska3-conda --> 4.0.1-py36_0 https://icxc.harvard.edu/aspect/ska3-conda
    ska3-matlab: 2019.01.05-0 https://icxc.harvard.edu/aspect/ska3-conda --> 2019.01.10-0 https://icxc.harvard.edu/aspect/ska3-conda
```

Repeat on /proj/sot/ska3/matlab/test (in this case, also the flights).