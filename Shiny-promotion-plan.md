1. Promote conda channel from shiny to flight?
1. Shiny /proj/sot/ska3/flight HEAD and GRETA deployment
1. Wiki page shiny move/migration
1. Update install directions for users wiki page

# Shiny /proj/sot/ska3/flight HEAD and GRETA deployment

* Schedule downtime and notify users of ska3/flight

* Pause all cron jobs running out of ska3/flight as aca user
```
touch /proj/sot/ska/data/task_schedule/master_heart_attack 
```

* Review all jobs set to *not* stop and see which should be manually heart attacked [TODO]

* As aca user, move ska3/flight
```
cd /proj/sot/ska3
mv flight flight_pre_shiny
```

* As aca user, install a clean Miniconda into ska3/flight
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py38_4.8.3-Linux-x86_64.sha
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