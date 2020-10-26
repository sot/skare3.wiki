# Shiny Ska3 testing

## Test plan

If someone gets to it, it would be good to migrate timelines / cmd_states interrupt functionality to Shiny (current Ska2).

### Basics

- Pass ska_testr on linux (all tests run)
- Pass ska_testr on Mac Catalina (`run_testr --test-spec test_spec_SKA3`)
- Pass unit tests on Windows for all packages that have unit tests):
```
python -c "import acis_taco; acis_taco.test()"
python -c "import agasc; agasc.test()"
python -c "import annie; annie.test()"
python -c "import Chandra.cmd_states; Chandra.cmd_states.test()"
python -c "import Chandra.Maneuver; Chandra.Maneuver.test()"
python -c "import Chandra.Time; Chandra.Time.test()"
python -c "import chandra_aca; chandra_aca.test()"
python -c "import cxotime; cxotime.test()"
python -c "import kadi; kadi.test()"
python -c "import maude; maude.test()"
python -c "import mica; mica.test()"
python -c "import parse_cm; parse_cm.test()"
python -c "import proseco; proseco.test()"
python -c "import pyyaks; pyyaks.test()"
python -c "import Quaternion; Quaternion.test()"
python -c "import Ska.DBI; Ska.DBI.test()"
python -c "import Ska.engarchive; Ska.engarchive.test()"
python -c "import Ska.ftp; Ska.ftp.test()"
python -c "import Ska.Numpy; Ska.Numpy.test()"
python -c "import Ska.Shell; Ska.Shell.test()"
python -c "import Ska.tdb; Ska.tdb.test()"
python -c "import sparkles; sparkles.test()"
python -c "import xija; xija.test()"
```

### Community

#### ACIS ops

- Load review tools pass tests
- Functional verification of other important tools (as identified by ACIS ops)

#### HRC ops and IPI teams

- Load review tools pass tests (Ska3 dependence?)
- Functional verification of other important tools (as identified by HRC ops / IPI)

#### MTA

- Functional verification of flight-critical or important tools

#### ACA

- Load review tools pass tests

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