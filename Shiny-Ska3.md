This describes notes and actions related to development of the `Shiny` Ska3 distribution. The current definition of `shiny` is:

- Python 3.6.10
- Contains the latest releases of all the core dependencies. Currently numpy is at 1.18 but numpy 1.19rc1 is out and there will probably be a 1.19 release soon.
- Adds:
  - bootstrap-astropy for docs building
- Conda 4.8+
- Includes distributions built for linux (CentOS-7), MacOS (Catalina), Windows (Windows 10).

### Package details

`Chandra.Time` has a `shiny` branch that includes https://github.com/sot/Chandra.Time/pull/46 which changes the default behavior for times like `2001:001` (without hr/min/sec). Since this is likely to break some processing code, it is only being included in the shiny distribution.
