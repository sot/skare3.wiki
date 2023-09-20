## Overview

A subset of Ska3 packages provide functionality that is narrowly confined in scope and audience.
This includes a number of aspect trending packages or other processing packages (for cron jobs)
that support mission operations. In order to improve flexibility and reduce unnecessary labor
of full FSDS review, these packages are delegated from FSDS control to a lower level as detailed
in the table below.

These packages are labeled as "Non-FSDS packages" since they are part of the Ska3 runtime environment
but not directly controlled by FSDS.

| Package | Stakeholders |
| --- | --- |
| aca_hi_bgd | ACA, PCAD |
| aca_weekly_report | ACA |
| acdc | ACA, PCAD |
| acis_taco | ACA, ACIS, FOT MP |
| aimpoint_mon | ACA, PCAD |
| annie | ACA |
| astromon | ACA, PCAD |
| attitude_error_mon | ACA, PCAD |
| fid_drift_mon | ACA, PCAD |
| fss_check | ACA, PCAD |
| jobwatch | ACA |
| kalman_watch | ACA, PCAD |
| perigee_health_plots | ACA, PCAD |
| ska_report_ranges | ACA |
| vv_trending | ACA |
| twiki-wg | ACA |

## Update and control process

* Get internal review for an update in the Pull Request review.
* Make release for individual non-FSDS package on GitHub.
* Do additional release testing as needed.
* Get approval for promotion from other stakeholders as needed by email.

### Install

* Update skare3 environment-non-fsds.yml with new packages (with skare3 change control process)
* Install as aca user in ska3-flight on HEAD
   * `ska3`
   * `skare3-promote ...` # like skare3-promote twiki-wg==0.5.0 for each package to update
   * `curl -O https://raw.githubusercontent.com/sot/skare3/master/environment-non-fsds.yml` # this writes environment-non-fsds.yml in current directory so do this someplace where that's OK
   * `mamba env update -n base --file environment-non-fsds.yml`

### Post-install

As with any package update, review if post-install actions are needed, including:

* Review Ska cron jobs and see if the job specification is still appropriate
* Update cron job if necessary

