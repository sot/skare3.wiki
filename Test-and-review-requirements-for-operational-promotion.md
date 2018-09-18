This is a defines test requirements and review required for the initial release of Ska3 that will be flight-configured and formally approved for use in flight operations, including load review and mission planning.

# Documentation

- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-users
- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-maintainers

# Testing

## Linux supported platforms:

- 64-bit CentOS-5, CentOS-6, CentOS-7 on HEAD network
- 64-bit CentOS-5 on GRETA network (chimchim)
- 32-bit CentOS-5 on GRETA network (GRETA workstations)

- [ ] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests on supported platforms.  Some tests cannot run due to unavailable resources, or a non-requirement (e.g. updating Ska eng archive is done on CentOS-6, so that is the test requirement).
- [ ] Pass ACIS ops tests for load review software include LR script, non-load event tools and ACIS thermal model checks.
- [ ] Pass applicable FOT functional and regression tests using FOT Matlab tools on GRETA 32-bit to call Ska3 Python tools (e.g. Xija model evaluation, ACA dynamic aimpoint adjustment).
- [ ] (Optional) Pass starcheck tests using dev Py3-compatible version of starcheck

## MacOSX supported platforms:

- High Sierra (may work on others)

- [ ] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests.

## Windows supported platforms:

- 64-bit Windows on FOT laptops via the FOT custom build

- [ ] Pass applicable FOT functional and regression tests using FOT Matlab planning tools to call Ska3 Python tools (e.g. Xija model evaluation, ACA dynamic aimpoint adjustment).
- [ ] Pass applicable FOT functional and regression tests using run Ska3 Python tools directly, e.g. fetch engineering telemetry via chimchim remote access.

# Review

- [ ] Advertise code and documentation to ops community for review and comment.
- [ ] Require explicit concurrence from
  - [ ] FOM
  - [ ] LSE
  - [ ] FOT SW lead
  - [ ] Matlab tools lead
  - [ ] SOT MP representative
  - [ ] FOT MP manager
  - [ ] ACIS ops rep
  - [ ] HRC ops rep
  - [ ] HRC IPI team rep
  - [ ] Aspect (Aldcroft)
  - [ ] Ska (Connelly)
  - [ ] MTA (Sobolewska / Lina P-D)
- [ ] Formal approval at LR board (Wolk as FD)

# Deployment

- Ska3 is already installed on the supported platforms so no installation is required.
- Permissions for the Matlab-32 environment (used in FOT Matlab tools) may need update following approval of the first FOT Matlab tools release that uses Ska3.

