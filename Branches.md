# Overview
| Branch| Description | Remarks |
| --- | --- | --- |
| dev-base | Base installer, will install all packages. Will be replaced by dev-base-exp | Should be used on modern OS |
| dev-findpython | Same as dev-base, but ROOT will search for Python installation via `which python` | Might be required if Python is obtained in some extra way, e.g. via rh-python27 on SLC 6 |
| dev-nocmake | Same as dev-base, but no CMake will be built, instead the system wide CMake version will be used | Use if recent (3.6 and above) version of CMake is installed in `/usr/bin` or `/usr/sbin` |
| dev-nocmakenoroot | Same as dev-nocmakenoroot, but no ROOT will be built, instead the system wide version will be used, `$ROOTSYS` needs to be set| Use if recent (3.6 and above) version of CMake and ROOT (ROOT 6.08 and above) are available |
| dev-desynaf| Custom installer for installation on the DESY NAF | Only use on DESY NAF as it sets some hard-coded paths specific to DESY NAF |
| dev-base-exp| Base installer, experimental | Three install files, one for everything, one w/o cmake and one w/o cmake and ROOT |
| dev-desynaf-exp| Custom installer for installation on the DESY NAF | Only use on DESY NAF as it sets some hard-coded paths specific to DESY NAF |
| dev-findpython-exp | Same as dev-base-exp, but ROOT will search for Python installation via `which python` | Might be required if Python is obtained in some extra way, e.g. via rh-python27 on SLC 6 |
## Usage in Docker Images
| Distribution | Used Branch | gcc |
| --- | --- | --- |
| CernCentOS7 | dev-base | 6.2.1 |
| Fedora26 | dev-base | 7.1.1 |
| SLC6 | dev-findpython | 6.3.1 |
| Ubuntu17 | dev-base | 6.3.0 |
| ArchLinux | dev-nocmake | 7.1.1 |
| SLC6-devtoolset4 | dev-findpython | 5.3.1 |
