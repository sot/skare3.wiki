## Overview

A subset of Ska3 packages provide functionality that is narrowly confined in scope and audience.
This includes a number of aspect trending packages or other processing packages (for cron jobs)
that support mission operations. In order to improve flexibility and reduce unnecessary labor
of full FSDS review, these packages are delegated from FSDS control to a lower level as detailed
in the table below.

An exception in the list is replan_central, which is FSDS-controlled, but managed outside of ska3-flight.
It's review and promotion process is similar to the other packages except that FSDS remains a stakeholder.


| Package | Stakeholders |
| --- | --- |
| aca_hi_bgd | ACA, PCAD |
| aca_weekly_report | ACA |
| acdc | ACA, PCAD |
| acq_stat_reports | ACA |
| aimpoint_mon | ACA, PCAD |
| annie | ACA |
| astromon | ACA, PCAD |
| attitude_error_mon | ACA, PCAD |
| fid_drift_mon | ACA, PCAD |
| fss_check | ACA, PCAD |
| guide_stat_reports | ACA |
| jobwatch | ACA |
| kalman_watch | ACA, PCAD |
| obc_rate_noise_plots | ACA, PCAD |
| perigee_health_plots | ACA, PCAD |
| replan_central | ACA, HRC, ACIS, FSDS |
| schedule_view3 | ACA | 
| skare3_tools | ACA |
| ska_report_ranges | ACA |
| ska_trend.wrong_box_anom | ACA, PCAD |
| ska_trend.bad_periscope_gradient | ACA | 
| ska_trend.vv_trending | ACA |
| twiki-wg | ACA |

## Update and control process

* Get internal review for an update in the Pull Request review.
* Make release for individual package on GitHub.
* Do additional release testing as needed.
* Get approval for promotion from other stakeholders as needed by email.
* Update ska3-aca metapackage with new package(s) at the bottom if needed following `skare3` change control process.

### Install

#### On HEAD install into ska3-aca environment

* Log in as aca user on HEAD
* `source /proj/sot/ska3/aca/bin/ska_envs.csh`
* `skare3-promote ...` # E.g. `skare3-promote twiki-wg==0.5.0` for each package to update
* `conda update --update-all --override-channels -c https://icxc.cfa.harvard.edu/aspect/ska3-conda/flight`

#### Install / update for an environment other than ska3-aca (replan central is not included here)

* Download environment-non-fsds.yml to the current directory:

`curl -O https://raw.githubusercontent.com/sot/skare3/master/environment-non-fsds.yml`
* Install latest package versions:

`mamba update --file environment-non-fsds.yml`

### Post-install

* Close any skare3 issues for the installed packages with comments indicating the packages have been installed via non-fsds process.

As with any package update, review if post-install actions are needed, including:

* Review Ska cron jobs and see if the job specification is still appropriate
* Update cron job if necessary

