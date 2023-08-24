### Update

Check to see if package is non-fsds and who will need to approve updates (Stakeholders).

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

* Make release for individual non-fsds package on github
* Do additional release testing as needed
* Get approval for promotion from other stakeholders as needed 

### Install

* Update skare3 environment-non-fsds.yml with new packages (with skare3 change control process)
* Install as aca user in ska3-flight on HEAD
   * `ska3`
   * `skare3-promote ...` # like skare3-promote twiki-wg==0.5.0 for each package to update
   * `cd ~/git/skare3`
   * `git pull`
   * `mamba env update -n base --file environment-non-fsds.yml`

### Post-install

As with any package update, review if post-install actions are needed, including:

* Review Ska cron jobs and see if the pattern is still appropriate
* Update cron job if necessary

