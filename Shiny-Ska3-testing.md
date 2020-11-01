# Shiny Ska3 testing

## Test plan

### Basics

- Pass ska_testr on linux (all tests run via `run_testr`)
- Pass ska_testr on Mac Catalina, Windows 10 (`run_testr --test-spec test_spec_standalone`)

### Community

#### ACIS ops

- Load review tools pass all tests (unit/regression)
- Functional verification of other important tools (as identified by ACIS ops)

#### HRC ops and IPI teams

- Load review tools pass tests (Ska3 dependence?)
- Functional verification of other important tools (as identified by HRC ops / IPI)

#### MTA

- Functional verification of flight-critical or important tools

#### ACA

- Load review tools pass all tests (unit/regression)

#### FOT engineering

- Functional verification of important tools

#### FOT MP

- Functional verification of important tools (note: the MATLAB tools distribution ska3-matlab is not affected)

#### Ska3 cron processing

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