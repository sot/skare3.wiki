# Shiny Ska3 testing

## Test plan

### Basics

- Pass ska_testr on linux (all tests run via `run_testr`)
- Pass ska_testr on Mac Catalina, Windows 10 (`run_testr --test-spec test_spec_standalone`)

### ACIS ops

- Load review tools pass all tests (unit/regression)
- Functional verification of other important tools (as identified by ACIS ops)

### HRC ops and IPI teams

- Load review tools pass tests (Ska3 dependence?)
- Functional verification of other important tools (as identified by HRC ops / IPI)

### MTA

- Functional verification of flight-critical or important tools

### ACA

- Load review tools pass all tests (unit/regression)

### FOT engineering

- Functional verification of important tools

### FOT MP

- Functional verification of important tools (note: the MATLAB tools distribution ska3-matlab is not affected)

### Ska3 cron processing

#### acdc

**VC2 to L0**
```
c3po-v$ mkdir -p ~/git/acdc/regress_shiny/VC2
c3po-v$ cd ~/git/acdc/regress_shiny/
c3po-v$ cp /dsops/GOT/input/2020_2??_VC2* VC2/
c3po-v$ rm VC2/2020_201_VC2_Replica0_SFDU_64140.gz   # So dark cals align with flight
ska3-shiny-c3po-v$ acdc_process_vc2_to_l0 --vc2-root=VC2
******************************************
Running /proj/sot/ska3/shiny/lib/python3.8/site-packages/acdc/process_vc2_to_l0.py
acdc version: 4.5.1.dev8+g9416aad
Time: Mon Nov  2 04:54:20 2020
User: aldcroft
Machine: c3po-v.cfa.harvard.edu
Processing args:
{'data_root': '.',
 'log_level': 20,
 'vc2_glob': '????_???_VC2_Replica?_SFDU_*',
 'vc2_root': 'VC2'}
******************************************

#### Others
- aca_hi_bgd (currently running from a private `skare3` install on fido)
- aca_lts_eval: delete?
- acdc: test, but maybe forward-and-fix (FaF)
- acis_taco: test, but FaF?
- arc3: must test in a shiny install
- attitude_error_mon: FaF?
- eng_archive: test
- fss_check3: ?
- kadi: ?
- mica: ?
- skawatch3: daily, hourly ?
- twiki-wg: ?


## Test results