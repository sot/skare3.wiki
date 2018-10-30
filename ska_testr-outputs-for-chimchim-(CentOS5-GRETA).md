ska_testr outputs for chimchim (CentOS5 GRETA)

There are two understood test fails, due to resources not available on GRETA.

```
ska3-SOT@chimchim% ska_version
2018.10.05-77fdc3e

**************************************************************
***      Package                  Script            Status ***
*** ------------------ ---------------------------- ------ ***
***   Chandra.Maneuver                 test_unit.py   pass ***
***   Chandra.Maneuver           post_check_logs.py   pass ***
***       Chandra.Time                 test_unit.py   pass ***
***       Chandra.Time           post_check_logs.py   pass ***
*** Chandra.cmd_states                 test_unit.py   FAIL ***
*** Chandra.cmd_states           post_check_logs.py   FAIL ***
***         Quaternion                 test_unit.py   pass ***
***         Quaternion           post_check_logs.py   pass ***
***            Ska.DBI                 test_unit.py   pass ***
***            Ska.DBI           post_check_logs.py   pass ***
***          Ska.Numpy                 test_unit.py   pass ***
***          Ska.Numpy           post_check_logs.py   pass ***
***        Ska.ParseCM             test_unit_git.sh   ---- ***
***        Ska.ParseCM           post_check_logs.py   ---- ***
***          Ska.Shell                 test_unit.py   FAIL ***
***          Ska.Shell           post_check_logs.py   FAIL ***
***          Ska.Table             test_unit_git.sh   ---- ***
***          Ska.Table           post_check_logs.py   ---- ***
***     Ska.engarchive    test_make_archive_long.sh   ---- ***
***     Ska.engarchive                 test_unit.py   pass ***
***     Ska.engarchive           post_check_logs.py   pass ***
***            Ska.ftp                 test_unit.py   pass ***
***            Ska.ftp           post_check_logs.py   pass ***
***       Ska.quatutil             test_unit_git.sh   ---- ***
***       Ska.quatutil           post_check_logs.py   ---- ***
***            Ska.tdb                 test_unit.py   pass ***
***            Ska.tdb           post_check_logs.py   pass ***
***       acisfp_check              test_regress.sh   ---- ***
***       acisfp_check           post_check_logs.py   ---- ***
***       acisfp_check              post_regress.py   ---- ***
***              agasc                 test_unit.py   pass ***
***              agasc           post_check_logs.py   pass ***
***        chandra_aca                 test_unit.py   pass ***
***        chandra_aca           post_check_logs.py   pass ***
***            cxotime                 test_unit.py   pass ***
***            cxotime           post_check_logs.py   pass ***
***          dea_check              test_regress.sh   ---- ***
***          dea_check           post_check_logs.py   ---- ***
***          dea_check              post_regress.py   ---- ***
***          dpa_check              test_regress.sh   ---- ***
***          dpa_check           post_check_logs.py   ---- ***
***          dpa_check              post_regress.py   ---- ***
***               kadi         test_regress_long.sh   ---- ***
***               kadi                 test_unit.py   pass ***
***               kadi           post_check_logs.py   pass ***
***               kadi         post_regress_long.py   ---- ***
***              maude                 test_unit.py   pass ***
***              maude           post_check_logs.py   pass ***
***               mica                 test_unit.py   pass ***
***               mica           post_check_logs.py   pass ***
***   package_manifest              test_regress.sh   pass ***
***   package_manifest           post_check_logs.py   pass ***
***   package_manifest              post_regress.py   pass ***
***           parse_cm                 test_unit.py   pass ***
***           parse_cm           post_check_logs.py   pass ***
***         psmc_check              test_regress.sh   ---- ***
***         psmc_check           post_check_logs.py   ---- ***
***         psmc_check              post_regress.py   ---- ***
***             pyyaks                 test_unit.py   pass ***
***             pyyaks           post_check_logs.py   pass ***
***          starcheck              test_regress.sh   ---- ***
***          starcheck           post_check_logs.py   ---- ***
***          starcheck              post_regress.py   ---- ***
***          timelines test_unit_git_sybase_long.sh   ---- ***
***          timelines           post_check_logs.py   ---- ***
***               xija                 test_unit.py   pass ***
***               xija           post_check_logs.py   pass ***
**************************************************************


```