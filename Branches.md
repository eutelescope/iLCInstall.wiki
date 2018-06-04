# Overview
| Branch| Description | Remarks |
| --- | --- | --- |
| dev-base | Base installer, will install all packages. | Should be used on modern OS |
| dev-findpython | Same as dev-base, but ROOT will search for Python installation via `which python` | Might be required if Python is obtained in some extra way, e.g. via rh-python27 on SLC 6 |
| dev-desynaf| Custom installer for installation on the DESY NAF | Only use on DESY NAF as it sets some hard-coded paths specific to DESY NAF |

In the `examples/eutelescope` subdirectory, there are three installation files. `release-standalone.cfg` will perform a full install, including ROOT and CMake. The `release-nocmake.cfg` will skip the CMake installation and the `release-nocmakenoroot.cfg` will skip ROOT as well as CMake.

## Usage in Docker Images
| Distribution | Used Branch | gcc |
| --- | --- | --- |
| CernCentOS7 | dev-base | 6.3.1 |
| Fedora26 | dev-base | 7.3.1 |
| Fedora28 | dev-base | 8.1.1 |
| SLC6 | dev-findpython | 6.3.1 |
| Ubuntu17 | dev-base | 7.2.0 |
| Ubuntu18 | dev-base | 7.3.0 |
| ArchLinux | dev-base| 8.1.0 |
| Debian9 | dev-base | 6.3.0 |
| openSUSE | dev-base | 7.3.1 |

