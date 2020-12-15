1. Promote conda channel from shiny to flight
1. Set a calendar reminder to remove archived version of ska3/flight (`flight-2020.12`)
1. Shiny /proj/sot/ska3/flight HEAD and GRETA deployment
1. Wiki page shiny move/migration
1. Update install directions for users wiki page
1. Fallback

# Promote conda channel from shiny to flight

* Remove symbolic link mapping flight repo to shiny
* Move shiny conda repo to flight named directory

On HEAD as aca user:
```
cd /proj/sot/ska/www/ASPECT_ICXC/ska3-conda
rm flight
mv shiny flight
rm -rf shiny-*  # old testing channels
mkdir flight-2020.12
mv core core-pkg-repo icons index.html linux-32 linux-64 osx-64 noarch windows channeldata.json \
   flight-2020.12 
```

# Shiny /proj/sot/ska3/flight GRETA deployment

* Schedule downtime and notify users of ska3/flight on GRETA

* Stop ska sync cron task by commenting out the line in the crontab.

* As SOT user move /proj/sot/ska3/flight
```
cd /proj/sot/ska3
mv flight flight-2020.12
```

* As SOT user, install a clean Miniconda into ska3/flight 
```
wget https://icxc.harvard.edu/aspect/ska3-conda/Miniconda3-py38_4.8.3-Linux-x86_64.sh
bash Miniconda3-py38_4.8.3-Linux-x86_64.sh -b -p /proj/sot/ska3/flight  
```

* As SOT user, install the ska3 packages into the root environment, confirming that 2020.14 flight is installed by default

```
setenv PATH /proj/sot/ska3/flight/bin:$PATH

conda install --override-channels -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/flight \
  ska3-flight ska3-perl
```

* As SOT user, set up data link
```
cd /proj/sot/ska3/flight
ln -s /proj/sot/ska/data ./
```

* Quick sanity check use `cheta` and `matplotlib`
```
ipython --matplotlib
from cheta import fetch
dat = fetch.Msid('tephin', '2020:001', '2020:030')
dat.plot()
```

* Run post-install Ska integration tests (useful given the full install):
```
cd ~/git/ska_testr
run_testr
```

* As SOT user, install sync_ska_data_occ [TODO]
* Restart sync job

# Shiny /proj/sot/ska3/flight HEAD deployment

* Schedule downtime and notify users of ska3/flight

* Do we need to pause any remote jobs?  I think the sync jobs running on GRETA push logs to /home/kadi/occ_ska_sync_logs not a /proj/sot/ska3/flight area so that shouldn't break.

* Pause all cron jobs running out of ska3/flight as aca user
```
touch /proj/sot/ska/data/task_schedule/master_heart_attack 
```

* Review all jobs set to *not* stop and see which should be manually heart attacked [TODO]

Note that we are still likely to get cron task warnings, as the cron tasks are going to be trying to run ska3/flight/skare which will be missing.  I'm not actually sure that the heart attacks are going to help, but it seems more controlled.

* As aca user, move ska3/flight
```
cd /proj/sot/ska3
mv flight flight-2020.12
```

* As aca user, install a clean Miniconda into ska3/flight
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py38_4.8.3-Linux-x86_64.sh
bash Miniconda3-py38_4.8.3-Linux-x86_64.sh -b -p /proj/sot/ska3/flight  
```
* As aca user, install the ska3 packages into the root environment, confirming that 2020.14 flight is installed by default

```
setenv PATH /proj/sot/ska3/flight/bin:$PATH

conda install --override-channels -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/flight \
  ska3-flight ska3-perl
```

* As aca user, set up data and www links

```
cd /proj/sot/ska3/flight
ln -s /proj/sot/ska/data ./
ln -s /proj/sot/ska/www ./
```

* Quick sanity check use `cheta` and `matplotlib`
```
ipython --matplotlib
from cheta import fetch
dat = fetch.Msid('tephin', '2020:001', '2020:030')
dat.plot()
```

* Run post-install Ska integration tests (useful given the full install):
```
cd ~/git/ska_testr
run_testr
```

* As aca user, manually install all ska3 packages that are installed via Makefile:
  arc, attitude_error_mon, skawatch, twiki-wg, fss_check3, obc_rate_noise_plots

In each case get into the git repository, check out the latest tagged release
and then install with `make install`.

* Set any jobs currently running ska3-shiny to ska3 flight [TODO]:
aca_hi_bgd, aca_weekly_report, eng archive sync, kadi, mica, perigee_health

* Restart cron jobs by removing the master heart attack and job heart attack files.

* Notify community of all clear.

# Fallback

In the unlikely event of requiring a fallback to the current flight version 2020.12 
(using Python 3.6), this can be done easily on HEAD and GRETA with:
```
cd /proj/sot/ska3
mv flight flight-2020.14
mv flight-2020.12 flight
```