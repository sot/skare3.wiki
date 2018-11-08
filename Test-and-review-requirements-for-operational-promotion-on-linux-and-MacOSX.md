This page defines test requirements and review required for the initial release of Ska3 that will be flight-configured and formally approved for use in flight operations, including load review and mission planning.

# Documentation

- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-users
- https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-maintainers

# Testing

## Linux supported platforms:

- 64-bit CentOS-6 on HEAD network
- 64-bit CentOS-7 on HEAD network
- 64-bit CentOS-5 on GRETA network (chimchim)

- [x] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests on supported platforms.  Some tests cannot run due to unavailable resources, or a non-requirement (e.g. updating Ska eng archive is done on Ska2, so the update/long regression tests are not required on Ska3).
- [x] Pass ACIS ops tests for load review software include LR script, non-load event tools and ACIS thermal model checks using CentOS-7 on HEAD.

## MacOSX supported platform:

- High Sierra (may work on others)

- [x] Pass applicable [ska_testr](https://github.com/sot/ska_testr) tests on supported platform.

# Review

- [x] Advertise code and documentation to ops community for review and comment.
- [x] Require explicit concurrence from
  - [x] FOM
  - [x] LSE
  - [x] FOT SW lead
  - [x] SOT MP representative
  - [x] FOT MP manager
  - [x] ACIS ops rep
  - [x] HRC ops rep
  - [x] HRC IPI team rep
  - [x] Aspect (Aldcroft)
  - [x] Ska (Connelly)
  - [x] MTA (Sobolewska / Lina P-D)
- [ ] Formal approval at LR board (Wolk as FD)

# Deployment

- Ska3 is already installed on the supported platforms so no installation is required.
- Permissions for the Matlab-32 environment (used in FOT Matlab tools) may need update following approval of the first FOT Matlab tools release that uses Ska3.

