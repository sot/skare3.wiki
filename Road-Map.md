* SCM single-source version [(This is the main issue in skare3)](https://github.com/sot/skare3/issues/240)
  * Modify all setup.py, remove all version.py in ska3-flight packages (done)
  * create git branches for all (done)
  * Modify skare3 to propagate version all the way into conda environment (done)
  * build all conda packages (done, test packages are in /proj/sot/ska/jgonzalez/scm_versions)
  * Tests:
    * Check all versions (conda, __version__) make sense (done)
    * Run testr tests on HEAD
      * For the purpose of testing, Quaternion's scm_version branch was rebased to current released version. The master was not passing tests.
      * Ska.ParseCM and Ska.quatutils `test_unit_git.sh` fails.
    * any other test required? documentation?
  * Review and merging
    * all packages will have their own PR ([see list below](#scm-single-source-changes))
    * Representative packages can be reviewed in detail ([see list below](#scm-single-source-changes))
    * Javier will merge the rest based on that review.
* Native namespaces. The procedure will be like with scm version and will be done as soon as the scm_version branches are merged:
   * create `namespace_package` branches for all (see list below)
   * remove all Ska/__init__.py and Chandra/__init__.py files
   * build all conda packages
   * test
     * testr SKA3_HEAD
     * other configurations?
   * review one representative case and merge.
* Kadi update Django to 2.2
* Shiny branch
* MATLAB 2019_210
   * ska3-matlab is in freeze for this release with the pkgs in [#222](https://github.com/sot/skare3/pull/222)
   * currently planned for FDB on 23-Jan-2020

## SCM single-source changes (and PRs)

This is the list of all packages (and corresponding PR). Packages in bold are the ones I propose as representatives for review.

* **[ska_helpers](https://github.com/sot/ska_helpers/pull/1)** (scm helper function)
* **[skare3](https://github.com/sot/skare3/pull/241)** (conda packaging)
* **[eng_archive](https://github.com/sot/eng_archive/pull/187)** (needs rebase)
* **[starcheck](https://github.com/sot/starcheck/pull/338)**
* **[kadi](https://github.com/sot/kadi/pull/150)** 
* **[Ska.tdb](https://github.com/sot/Ska.tdb/pull/9)** (removed version.py, version changed in doc/conf.py) (???)
* **[acis_taco](https://github.com/sot/acis_taco/pull/14)** (simple case, changed __version__, version changed in doc/conf.py) similar to: [agasc](https://github.com/sot/agasc/pull/39)
* **[Ska.arc5gl](https://github.com/sot/Ska.arc5gl/pull/5)** (simple case, added __version__) similar to: [Ska.astro](https://github.com/sot/Ska.astro/pull/5)
* **[maude](https://github.com/sot/maude/pull/19)** (simple case, changed __version__) similar to: [Chandra.Time](https://github.com/sot/Chandra.Time/pull/36), [Quaternion](https://github.com/sot/Quaternion/pull/22), [Ska.DBI](https://github.com/sot/Ska.DBI/pull/13), [Ska.File](https://github.com/sot/Ska.File/pull/6), [Ska.Matplotlib](https://github.com/sot/Ska.Matplotlib/pull/10), [Ska.Numpy](https://github.com/sot/Ska.Numpy/pull/3), [Ska.ParseCM](https://github.com/sot/Ska.ParseCM/pull/4), [Ska.Shell](https://github.com/sot/Ska.Shell/pull/14), [Ska.Sun](https://github.com/sot/Ska.Sun/pull/7), [Ska.ftp](https://github.com/sot/Ska.ftp/pull/17), [Ska.quatutil](https://github.com/sot/Ska.quatutil/pull/6), [acdc](https://github.com/sot/acdc/pull/44), [annie](https://github.com/sot/annie/pull/95), [chandra_aca](https://github.com/sot/chandra_aca/pull/87), [cxotime](https://github.com/sot/cxotime/pull/3), [Chandra.Maneuver](https://github.com/sot/Chandra.Maneuver/pull/15), [Chandra.cmd_states](https://github.com/sot/cmd_states/pull/47), [mica](https://github.com/sot/mica/pull/211), [parse_cm](https://github.com/sot/parse_cm/pull/19), [proseco](https://github.com/sot/proseco/pull/314), [pyyaks](https://github.com/sot/pyyaks/pull/9), [ska_path](https://github.com/sot/ska_path/pull/5), [ska_sync](https://github.com/sot/ska_sync/pull/14), [sparkles](https://github.com/sot/sparkles/pull/131), [tables3_api](https://github.com/sot/tables3_api/pull/3), [testr](https://github.com/sot/testr/pull/19), [xija](https://github.com/sot/xija/pull/71)

## Namespace package changes (and PRs)
the following packages will be modified:
- Chandra.Maneuver
- Chandra.Time
- Chandra.cmd_states
- Ska.DBI
- Ska.File
- Ska.Matplotlib
- Ska.Numpy
- Ska.ParseCM
- Ska.Shell
- Ska.Sun
- Ska.arc5gl
- Ska.astro
- Ska.engarchive
- Ska.ftp
- Ska.quatutil
- Ska.tdb