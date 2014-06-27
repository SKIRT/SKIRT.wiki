**SKIRT -- An advanced radiative transfer code**
_© Astronomical Observatory, Ghent University_

# Release notes

[v7.1 release notes](https://github.com/SKIRT/SKIRT/wiki/v7.1-release-notes)
[v7.1 release notes](../v7.1-release-notes)

This page provide information on some important changes to the SKIRT code. The most recent changes are listed first.

## v7.1
June 25, 2007

This is the first stable version of SKIRT 7, and the first public release of the SKIRT source code.

- New environment
  - move to GitHub (supporting open source collaboration)
  - move to Qt 5.2 (which is compatible with Mac OS X 10.9) and Qt Creator 3.0
  - move to C++11 (so that we can begin to use the language extensions)
  - remove the DustEM Fortran code (and thus the option to use DustEM for dust emission calculations)
- Build process
  - each subdirectory is a separate subproject that creates a “library” (or an executable at the top level)
  - SKIRT and FitSKIRT are part of a single “tree” of subprojects
  - changes to the SKIRT project are thus automatically adopted by the FitSKIRT project
  - circular dependencies between libraries are automatically detected (since no longer possible)
  - changes in SKIRT that would break the FitSKIRT build are now automatically detected
  - include the code for cfitsio3360.tar.gz in the build tree, removing all external dependencies except for Qt
  - include the code for the DoxStyle source comments streamliner in the build tree
  - provide unique git "version number" in welcome message (replacing svn version number)
  - update the scripts for building Qt and SKIRT, and for building and publishing the documentation
    (on desktops use Qt Creator; on servers use "make" shell script)
- New features
  - incorporate dust grain compositions for Forsterite, Enstatite, and Min's amorphous silicates
  - allow combining built-in and imported stellar geometries (e.g. AGN plus SPH galaxy) -- requires ski file upgrade