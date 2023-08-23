

Install non-fsds package updates:

* Make release for individual non-fsds package on github
* Do additional release testing as needed
* Get approval for promotion from other stakeholders as needed 
* Update skare3 environment-non-fsds.yml with new packages (with skare3 change control process)
* Install as aca user in ska3-flight on HEAD
   * `ska3`
   * `skare3-promote ...` # like skare3-promote twiki-wg==0.5.0
   * `cd ~/git/skare3`
   * `git pull`
   * `mamba env update -n base --file environment-non-fsds.yml`
