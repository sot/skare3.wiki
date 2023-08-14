

Install non-fsds package updates:

* Make release for individual non-fsds package on github
* Do additional release testing as needed
* Get approval for promotion from other stakeholders as needed 
* Install as aca user in ska3-flight on HEAD
   * `ska3`
   * `skare3-promote ...` # needs update to work with non-metapackages
   * `cd ~/git/skare3`
   * `git pull`
   * `mamba env update -n base --file environment-non-fsds.yml`
