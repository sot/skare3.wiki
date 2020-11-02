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

Run with 
```
c3po-v$ mkdir -p ~/git/acdc/regress_shiny/VC2
c3po-v$ cd ~/git/acdc/regress_shiny/
c3po-v$ cp /dsops/GOT/input/2020_2??_VC2* VC2/
c3po-v$ rm VC2/2020_201_VC2_Replica0_SFDU_64140.gz   # So dark cals align with flight
ska3-shiny-c3po-v$ python -m acdc.process_vc2_to_l0 --vc2-root=regress_shiny/VC2
ska3-shiny-c3po-v$ python -m acdc.process_l0_to_quads --data-root=regress_shiny --start 2020:205
ska3-shiny-c3po-v$ python -m acdc.process_quads_to_cals --data-root=regress_shiny
ska3-shiny-c3po-v$ python -m acdc.make_reports --data-root=regress_shiny
```

*Check results:*

- [x] All processing runs successfully with reasonable outputs
- [x] Output report for 2020:281 cal looks reasonable
- [x] Output calibration image is consistent with flight (with note)

*Note on comparing outputs:*

The date of the cals changed by about a minute because of this bug fix: https://github.com/sot/acdc/commit/d92991c.

The temperature values assigned to cals varied in this process by up to 0.07 C compared to flight.
This is likely because flight processing is done soon after the cal and can be using
available MAUDE telemetry from realtime. This will generate differences because the
temperatures are not available during the VC2 readout interval.

In any case the temperature difference and associated dark cal image differences are
well within the uncertainties. For the 2020:281 cal the diffs are:
- Mean: 0.003 e-/sec
- Stddev: 0.26 e-/sec
- Max: 27 e-/sec for a pixel with dark cal 16350 e-/sec
```
dat1 = fits.open('cals/flight/2020/281/cal_2020_281_20_30_48.fits.gz')[0].data
dat2 = fits.open('/proj/sot/ska/data/acdc/cals/flight/2020/281/cal_2020_281_20_31_22.fits.gz')[0].data
diff = dat1 - dat2                                                                                            
np.max(np.abs(diff))                                                                                          
27.182617
np.mean(diff)                                                                                                 
0.003512515
np.std(diff)                                                                                                 
0.26346657
np.argmax(np.abs(diff))                                                                                      
812785
dat1.ravel()[812785]                                                                                         
16369.87
dat2.ravel()[812785]                                                                                         
16342.6875
```
#### acis_taco


      
#### Others
- aca_hi_bgd (currently running from a private `skare3` install on fido)
- aca_lts_eval: delete?
- arc3: must test in a shiny install
- attitude_error_mon: FaF?
- eng_archive: regression and unit tests provide full coverage
- fss_check3: ?
- kadi: regression and unit tests provide full coverage
- mica: ?
- skawatch3: daily, hourly ?
- twiki-wg: ?


## Test results