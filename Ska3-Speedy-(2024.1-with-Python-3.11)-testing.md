## Summary

This document describes testing plans and results for the transition to 2024.1, with Python 3.11 and updates to most of the core packages such as NumPy and Astropy. (Last year's testing: [[Ska3-prime testing | Ska3-prime-(2023.1-with-Python-3.10)-testing]])

Because of the significant and sweeping changes in the core packages that comprise Ska3, teams that use Ska3 as part of flight operations are responsible for the following:
- Performing an audit to identify critical tools or software that depend on Ska3
- Testing those tools using the Ska3 prime environment
- Reporting results by directly editing this page, either with the results in full or by inserting a link to a separate test results page.

**Forward and Fix**

It is worth noting that many tools are not flight critical and being broken for a week or two is tolerable.  In those cases the most efficient path may be "forward and fix". In other words, plan to wait until the promotion of Ska3 shiny to flight and then test at that time. This can be a useful strategy for tools where it is difficult to perform independent testing, e.g. if there are hardwired data paths.

Even in these cases it is important to identify in advance such tools along with a post-promotion test plan. "Testing" will likely consist of running the tool and evaluating the outputs for correctness.

## Core functionality (Ska3 team responsibility)

Core testing is done via the [Ska3 integration testing package](https://github.com/sot/ska_testr) which consists of running available package unit tests and regression test scripts using machinery in the [testr package](https://github.com/sot/testr). This is done with the `run_testr` command, where some tests may be skipped on standalone platforms.

Current results for 2023.1rc12

See the test outputs are shown in:
- https://icxc.cfa.harvard.edu/aspect/skare3/testr/releases/


## Teams

### ACA

- [ ] Load review tools pass all tests (unit/regression)
- [ ] sparkles/proseco pass all unit tests.
- [ ] starcheck - ran full regression test set with /proj/sot/ska3/test with starcheck version 14.0.2 (in test and release).


### FOT Mission Planning

- [ ] FOT MP review and comments below

### HRC ops

- [ ] HRC team review and comments below


### MTA

Is MTA still using a private version of SKA?

### SOT MP


## Ska3 cron processing

### acdc

#### Date: 2024 Mar 7 - JC

Run with 
```
c3po-v$ cd /tmp
c3po-v$ mkdir -p acdc/regress_speedy/VC2
# Get enough data to make the last report
c3po-v$ cp /dsops/GOT/input/2024*VC2* acdc/regress_speedy/VC2
c3po-v$ cp /dsops/GOT/input/2023*VC2* acdc/regress_speedy/VC2
c3po-v$ acdc_process_vc2_to_l0 --vc2-root=acdc/regress_speedy/VC2 --data-root=acdc/regress_speedy
c3po-v$ acdc_process_l0_to_quads --data-root=acdc/regress_speedy --start 2023:346
# Edit vc2_index.dat to just have entries after 2023:346
c3po-v$ acdc_process_quads_to_cals --data-root=acdc/regress_speedy
c3po-v$ acdc_make_reports --data-root=acdc/regress_speedy
mkdir /proj/sot/ska/www/ASPECT_ICXC/test_review_outputs/acdc-speedy
cp -Ruva acdc /proj/sot/ska/www/ASPECT_ICXC/test_review_outputs/acdc-speedy
cd /proj/sot/ska/www/ASPECT_ICXC/test_review_outputs/acdc-speedy
rm -R acdc/regress_speedy/VC2
rm -R acdc/regress_speedy/2023/
rm -R acdc/regress_speedy/2024/
```

Checks:

- [x] All processing runs successfully with reasonable outputs
- [x] Output report for 2024:037 cal looks reasonable - https://icxc.cfa.harvard.edu/aspect/test_review_outputs/acdc-speedy/acdc/regress_speedy/cals/flight/2024/037/report_2024_037_00_48_37/
- [x] Output calibration image is consistent with flight 

#### Note on comparing outputs:

The temperature values assigned to cals varied in this process by up to 0.08 C compared to flight.
This is likely because flight processing is done soon after the cal and can be using
available MAUDE telemetry from realtime. This will generate differences in temperatures and
mask values because the temperatures are not available during the VC2 readout interval.

I'm not actually sure about the mask values with differences up to 2 values, but these appear benign.

#### Diffs:

For the 2024:037 cal the diffs are:
```

In [1]: from astropy.io import fits
In [2]: dat1 = fits.open('/proj/sot/ska/data/acdc/cals/flight/2024/037/cal_2024_037_00_48_37.fits.gz')[0].data
In [5]: dat2 = fits.open('/proj/sot/ska/www/ASPECT_ICXC/test_review_outputs/acdc-speedy/acdc/regress_speedy/cals/flight/202
   ...: 4/037/cal_2024_037_00_48_37.fits.gz')[0].data
In [6]: diff = dat1 - dat2
In [8]: import numpy as np
In [9]: argmax = np.argmax(np.abs(diff)).flatten()[0]

In [10]: print(
    ...:     f"Mean diff: {np.mean(diff)}",
    ...:     f"Diff std dev: {np.std(diff)}",
    ...:     f"Max diff: {np.max(np.abs(diff))} ({dat1.ravel()[argmax]}, {dat2.ravel()[argmax]})",
    ...: )
Mean diff: 0.006854452658444643 Diff std dev: 0.17772634327411652 Max diff: 20.413330078125 (513.530029296875, 493.11669921875)
```

### acis_taco

#### Date: 2024 Mar 6 - JC

Reprocess current week (MAR0424.pkl) with Ska3-flight and 2024.1:
```
cd /tmp
mkdir acis_taco
cd acis_taco
mkdir flight
mkdir speedy
/proj/sot/ska3/flight/bin/skare /proj/sot/ska3/flight/share/acis_taco/make_esaview_data.py --nweeks=1 --data-root=flight
/proj/sot/ska3/test/bin/skare /proj/sot/ska3/test/share/acis_taco/make_esaview_data.py --nweeks=1 --data-root=speedy
```
Then from `ipython` 
```
import pickle
import numpy as np                                                                                                 
dat1 = pickle.load(open('/tmp/acis_taco/flight/MAR0424.pkl', 'rb'))                                         
dat2 = pickle.load(open('/tmp/acis_taco/speedy/MAR0424.pkl', 'rb')) 
np.all(dat1['illums'] == dat2['illums'])  # True
np.all(dat1['times'] == dat2['times'])  # True
```

#### Result:
- [x] OK

### aca_hi_bgd

#### Date:

Prime test plan:
 * [ ] Run aca_hi_bgd_update "live" into the real data/web area with shiny test environment
 * [ ] Confirm no errors from the script
 * [ ] Confirm output main page at https://cxc.cfa.harvard.edu/mta/ASPECT/aca_hi_bgd_mon/ has expected formatting
 * [ ] Confirm a generation of a new report matches style and content of previous reports
    * [ ] Obsid  made with prime: https://cxc.cfa.harvard.edu/mta/ASPECT/aca_hi_bgd_mon/events/obs_65524/index.html
 * [ ] Confirm email notification on new event works (65524, 27689)

#### Comments:

### arc

#### Date: 2024 Mar 6 - JC

Setup:
```
# as aca user

rm /proj/sot/ska3/test/data/arc3
# Make a new dir for speedy testing
mkdir /proj/sot/ska3/test/data/arc3
# Copied the /proj/sot/ska/data/arc3 contents into that directory
rsync -aruvz /proj/sot/ska/data/arc3/* /proj/sot/ska3/test/data/arc3/

rm /proj/sot/ska3/test/www/ASPECT/arc3

cd ~/git/arc
git checkout 4.8.0
source /proj/sot/ska3/test/bin/ska_envs.csh
make -n install # check paths 
make install
```

Then ran the task pieces by hand to look for errors at the console:
```
aca-fido> /proj/sot/ska3/test/share/arc3/get_iFOT_events.pl
aca-fido> /proj/sot/ska3/test/share/arc3/get_web_content.pl
aca-fido> /proj/sot/ska3/test/share/arc3/get_goes_x.py --h5=/proj/sot/ska3/test/data/arc3/GOES_X.h5
aca-fido> /proj/sot/ska3/test/share/arc3/plot_goes_x.py --h5=/proj/sot/ska3/test/data/arc3/GOES_X.h5 --out=/proj/sot/ska3/test/www/ASPECT/arc3/goes_x.png
aca-fido> /proj/sot/ska3/test/share/arc3/get_ace.py --h5=/proj/sot/ska3/test/data/arc3/ACE.h5
WARNING: AstropyDeprecationWarning: "Reader" was deprecated in version 6.0 and will be removed in a future version. 
        Use "format" instead. [__main__]
aca-fido> /proj/sot/ska3/test/share/arc3/get_hrc.py --h5=/proj/sot/ska3/test/data/arc3/hrc_shield.h5 --data-dir=/proj/sot/ska3/test/data/arc3
aca-fido> /proj/sot/ska3/test/share/arc3/plot_hrc.py --h5=/proj/sot/ska3/test/data/arc3/hrc_shield.h5 --out=/proj/sot/ska3/test/www/ASPECT/arc3/hrc_shield.png
aca-fido> /proj/sot/ska3/test/share/arc3/make_timeline.py --data-dir=/proj/sot/ska3/test/data/arc3

aca-fido> /proj/sot/ska3/test/share/arc3/arc.pl 
aca-fido> /proj/sot/ska3/test/share/arc3/arc.pl -config arc3:arc_ops
aca-fido> /proj/sot/ska3/test/share/arc3/arc_time_machine.pl 


mkdir /proj/sot/ska/www/ASPECT/arc3_speedy_test/
cp -Ruva /proj/sot/ska3/test/www/ASPECT/arc3/* /proj/sot/ska/www/ASPECT/arc3_speedy_test/
```


Examined output at https://cxc.cfa.harvard.edu/mta/ASPECT/arc3_speedy_test/ and checked:
 * [x] HTML has right dates
 * [x] snapshot content appears correct
 * [x] plots match flight bye eye

I note the DeprecationWarning on get_ace that should probably get fixed but is not a lien. 


### attitude_error_mon

#### Date:

On-the-side testing:

```
# remove symlink
rm /proj/sot/ska3/test/data/attitude_error_mon
# make test directory
mkdir /proj/sot/ska3/test/data/attitude_error_mon
# seed with flight data
cp -Ruva /proj/sot/ska/data/attitude_error_mon/* /proj/sot/ska3/test/data/attitude_error_mon
```
Install and test as aca user
```
aca-fido% source /proj/sot/ska3/test/bin/ska_envs.csh
aca-fido% cd ~/git/attitude_error_mon
aca-fido% make install
aca-fido% python /proj/sot/ska3/test/share/attitude_error_mon/att_err_mon.py --outdir ${SKA}/www/ASPECT/attitude_error_mon --datadir ${SKA}/data/attitude_error_mon
aca-fido% mkdir /proj/sot/ska/www/ASPECT/attitude_error_mon_prime
aca-fido% rsync -aruvz /proj/sot/ska3/test/www/ASPECT/attitude_error_mon/* /proj/sot/ska/www/ASPECT/attitude_error_mon_prime/

```
Test at command line for no errors

Works to make reasonable output:
* [ ] script runs without error
* [ ] plots are reasonable at [cxc.harvard.when](https://cxc.cfa.harvard.edu/mta/ASPECT/attitude_error_mon_prime/) compared to current "flight" plots

### cheta

#### Date:

- [ ] `cheta_sync` from 2024.1 ran with no errors.

Regression and unit tests provide full coverage of package user functionality and daily cron updates.

### fss_check3 

?

### kadi

No extra tests. Regression and unit tests provide full coverage of package user functionality and daily cron updates.

### arc5gl

#### Date: 2024 Mar 6 - JC

- [x] confirm cmdline works fine in test environment to fetch files

### mica

No extra tests. Regression and unit tests provide full coverage of package user functionality and daily cron updates.

### perigee_health_plots

not tested.  Can be updated quickly if issues pop up.


### skawatch3

#### Date:

- [ ] skawatch.py and hourly_watch.py run without error in the test environment.
- [ ] html outputs look reasonable to visual inspection
- [ ] OK

tests in the repository appear out-of-date, and some fail (and fail the same ways in ska3/flight).

### twiki-wg

* Not critical, forward and fix.
