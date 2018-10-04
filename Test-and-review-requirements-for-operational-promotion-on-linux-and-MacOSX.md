This is a defines test requirements and review required for the initial release of Ska3 that will be flight-configured and formally approved for use in flight operations, including load review and mission planning.

# Documentation

- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-users
- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-maintainers

# Testing

## Linux supported platforms:

- 64-bit CentOS-6 on HEAD network
- 64-bit CentOS-7 on HEAD network
- 64-bit CentOS-5 on GRETA network (chimchim)
- 32-bit CentOS-5 on GRETA network (GRETA workstations)

- [ ] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests on supported platforms.  Some tests cannot run due to unavailable resources, or a non-requirement (e.g. updating Ska eng archive is done on CentOS-6, so that is the test requirement).
- [ ] Pass ACIS ops tests for load review software include LR script, non-load event tools and ACIS thermal model checks using CentOS-7 on HEAD.

## MacOSX supported platform:

- High Sierra (may work on others)

- [ ] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests on supported platform.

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

