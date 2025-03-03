This is the procedure to promote a major release of the Ska environment. This can be copied into the corresponding issue in order to help keep track of tasks. The last major update was [2025.1](https://github.com/sot/skare3/issues/1489).

1. Promote conda channel from test to flight
1. Set a calendar reminder to remove archived version of ska3/flight (`flight-2024`)
1. /proj/sot/ska3/flight HEAD and GRETA deployment
1. Update install directions for users wiki page
1. Do a starcheck run test with SOT MP
1. Update chimchim engarchive server to run out of ska3/flight on chimchim?
1. Fallback

(Last year's promotion plan: [[ Ska3-Speedy-Promotion-Plan| Ska3 Speedy Promotion Plan]]

# Promote conda channel from test to flight

- [ ] Pause cron jobs that rsync conda channels (kadi and aca users)
- [ ] Move `flight` channel to `flight-2024`, create new `flight` channel, and promote. On HEAD as aca user:
   ```
   cd /proj/sot/ska/www/ASPECT/ska3-conda
   mv flight flight-2024
   mkdir flight
   cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda
   mv flight flight-2024
   mkdir flight
   source /proj/sot/ska3/flight/bin/ska_envs.[c]sh
   conda index flight
   skare3-promote ...
   conda index -p /proj/sot/ska/www/ASPECT/ska3-conda/test/patch_instructions.tar.bz2 flight
   ```
   at this point it is possible that some packages need to be copied by hand from `flight-prime` into `flight`.

# GRETA deployment

- [ ] Schedule downtime and notify users of ska3/flight on GRETA
- [ ] Stop ska sync cron task by commenting out the line in the crontab.
- [ ] As SOT user move /proj/sot/ska3/flight
   ```
   cd /proj/sot/ska3
   mv flight flight-2024
   ```
- [ ] As SOT user on chimchim or cheru, install a clean Miniconda into ska3/flight 
   ```
   bash /proj/sot/ska3/Miniforge3-24.11.3-0-Linux-x86_64.sh -b -p /proj/sot/ska3/flight  
   eval "$(/proj/sot/ska3/flight/bin/conda shell.bash hook)"
   ```
- [ ] As SOT user, copy `condarc` from `/proj/sot/ska3/flight-2024`:
   ```
   cp /proj/sot/ska3/flight-2024/condarc /proj/sot/ska3/flight/
   ```
- [ ] As SOT user, install the ska3 packages into the root environment, confirming that ska3-flight 2023.1 is installed by default
   ```
   #setenv PATH /proj/sot/ska3/flight/bin:$PATH
   eval "$(/proj/sot/ska3/flight/bin/conda shell.bash hook)"
   conda install ska3-flight ska3-perl
   ```
- [ ] As SOT user, set up data link
   ```
   cd /proj/sot/ska3/flight
   ln -s /proj/sot/ska/data ./
   ```
- Create `pyc` files
  ```
  python -m compileall ${prefix}/lib
  ```
- Make sure that the linux group does not have write permission to files in the installation. If there is a file with write permission, one can do something like:
  ```
  chmod -R g-w ${prefix}/lib
  ```
- [ ] Quick sanity check use `cheta` and `matplotlib`
   ```
   ipython --matplotlib
   from cheta import fetch
   dat = fetch.Msid('tephin', '2020:001', '2020:030')
   dat.plot()
   ```
- [ ] Run post-install Ska integration tests (useful given the full install):
   ```
   cd ~/git/ska_testr 
   run_testr
   ```
- [ ] As SOT user, install sync_ska_data_occ
- [ ] Restart sync job

# HEAD deployment

- [ ] Schedule downtime and notify users of ska3/flight
- [ ] Pause all cron jobs running out of ska3/flight as aca user
   ```
   touch /proj/sot/ska/data/task_schedule/master_heart_attack 
   ```
- [ ] Pause Replan Central which has a heart attack override
   ```
   cd /proj/sot/ska/data/arc
   touch task_sched_heart_attack
   ```
   Note that we are still likely to get cron task warnings, as the cron tasks are going to be trying to run ska3/flight/skare which will be missing.  I'm not actually sure that the heart attacks are going to help, but it seems more controlled.
- [ ] As aca user, move ska3/flight
   ```
   cd /proj/sot/ska3
   mv flight flight-2024
   ```
- [ ] As aca user, install a clean Miniconda into ska3/flight
   ```
   bash /proj/sot/ska3/Miniforge3-24.11.3-0-Linux-x86_64.sh -b -p /proj/sot/ska3/flight
   eval "$(/proj/sot/ska3/flight/bin/conda shell.bash hook)"
   ```
- [ ] As aca user, copy `condarc` from `/proj/sot/ska3/flight-2024`:
   ```
   cp /proj/sot/ska3/flight-2024/condarc /proj/sot/ska3/flight/
   ```
- [ ] As aca user, install the ska3 packages into the root environment, confirming that ska3-flight 2023.1 is installed by default

   ```
   # setenv PATH /proj/sot/ska3/flight/bin:$PATH
   eval "$(/proj/sot/ska3/flight/bin/conda shell.bash hook)"
   conda install ska3-flight ska3-perl
   ```
- [ ] As aca user, set up data and www links
   ```
   cd /proj/sot/ska3/flight
   ln -s /proj/sot/ska/data ./
   ln -s /proj/sot/ska/www ./
   ```
- [ ] Quick sanity check use `cheta` and `matplotlib`
   ```
   ipython --matplotlib
   from cheta import fetch
   dat = fetch.Msid('tephin', '2020:001', '2020:030')
   dat.plot()
   ```
- As aca user, update from non-fsds environment file:
   ```
   eval "$(/proj/sot/ska3/test/bin/conda shell.bash hook)"
   cd ~/git/skare3
   conda env update -f environment-non-fsds.yml 
   ```
- Create `pyc` files
  ```
  python -m compileall ${prefix}/lib
  ```
- Make sure that the linux group does not have write permission to files in the installation. If there is a file with write permission, one can do something like:
  ```
  chmod -R g-w ${prefix}/lib
  ```
- As aca user, manually install ska3 packages that are installed via Makefile:

   - [ ] arc: 4.9.0

   In each case get into the git repository, check out the indicated release, and
   and then install with `make install` as aca user after sourcing into /proj/sot/ska3/flight/bin/ska_envs.sh if needed (SKA must be /proj/sot/ska3/flight).
- [ ] Run post-install Ska integration tests (useful given the full install; preferably run as an unprivileged user):
   ```
   cd ~/git/ska_testr
   run_testr
   ```
- [ ] Restart cron jobs by removing the master heart attack and job heart attack files.
   ```
   rm /proj/sot/ska/data/task_schedule/master_heart_attack
   rm /proj/sot/ska/data/arc/task_sched_heart_attack
   ```
- [ ] Notify community of all clear.

# Fallback

In the unlikely event of requiring a fallback to the current flight version 2023.10 
(using Python 3.10), this can be done easily on HEAD and GRETA with:
```
cd /proj/sot/ska3
mv flight flight-2025
mv flight-2024 flight
```