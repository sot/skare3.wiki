* SCM single-source version [(This is the main issue in skare3)](https://github.com/sot/skare3/issues/240)
  * Modify all setup.py, remove all version.py in ska3-flight packages (done pending testing)
  * create git branches for all (done pending testing)
  * Modify skare3 to propagate version all the way into conda environment (done pending testing)
  * build all conda packages (almost done pending testing, packages will be in /proj/sot/ska/jgonzalez/scm_versions)
  * Tests:
    * Run testr tests on HEAD (should be done on Friday 12/19/2019)
    * Check all versions (conda, __version__) make sense (done)
    * any other test required?
  * Review and merging
    * all packages will have their own PR (should be up on Friday 12/19/2019, Javier will provide a list below)
    * Representative packages can be reviewed in detail ([see list below](#scm-single-source-changes))
    * Javier will merge the rest based on that review.
* Kadi update Django to 2.2
* Shiny branch
* MATLAB 2019_210
   * ska3-matlab is in freeze for this release with the pkgs in [#222](https://github.com/sot/skare3/pull/222)
   * currently planned for FDB on 23-Jan-2020
* Native namespaces


## SCM single-source changes

This is the list of all packages. Packages in bold are the ones I propose as representatives for review.
* **ska_helpers** (scm helper function)
* **skare3** (conda packaging)
* **eng_archive** (needs rebase)
* **starcheck**
* **kadi** 
* **Ska.tdb** (removed version.py, version changed in doc/conf.py) (???)
* **acis_taco** (simple case, changed __version__, version changed in doc/conf.py) similar to: agasc
* **Ska.arc5gl** (simple case, added __version__) similar to: Ska.astro
* **maude** (simple case, changed __version__) similar to: Chandra.Time, Quaternion, Ska.DBI, Ska.File, Ska.Matplotlib, Ska.Numpy, Ska.ParseCM, Ska.Shell, Ska.Sun, Ska.ftp, Ska.quatutil, acdc, annie, chandra_aca, cxotime, Chandra.Maneuver, mica, parse_cm, proseco, pyyaks, ska_path, ska_sync, sparkles, tables3_api, testr, xija

