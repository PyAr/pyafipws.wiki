![GSoC](https://upload.wikimedia.org/wikipedia/commons/thumb/8/85/GSoC-icon.svg/100px-GSoC-icon.svg.png)![PyAr](https://avatars.githubusercontent.com/u/5481605?s=100&v=4)![Python](https://avatars.githubusercontent.com/u/1525981?s=100&v=4)![Github](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/Octicons-mark-github.svg/100px-Octicons-mark-github.svg.png)

# GSoC 2021 Summary

## Proposed Goals

* Merge back changes from previous GSoC(replace old M2Crypto with cryptography dependency)
* Convert to UTF-8 & Fix encoding issues
* Converting scripts to python entry points
* Merge Back Unit Tests & Add Unit Tests
* Using Pytest VCR to achieve Unit Test coverage
* Integration & Deployment
* Complete automated deployment to PyPI
* Support for dbf tables,xml,xls sheets and other libraries that need to be updated.

## Goals Achieved
* Branch **main** update: 

  * [PR#53 - Merge by Nicolas](https://github.com/PyAr/pyafipws/pull/53)

* Added pytest-vcr support:

  * [PR#56 - Enabled traffic recording in dummy test](https://github.com/PyAr/pyafipws/pull/56)

* Minor bugs fixed for PDF generation:

  * [PR#57 - fixed issues in PDF generation an added different time-zone support](https://github.com/PyAr/pyafipws/pull/57)

* Fixed wsaa cryptography merge issues:

  * [PR#58 - Fixed issues that arose from merging of cryptography changes instead of M2crypto in wsaa.py](https://github.com/PyAr/pyafipws/pull/58)

* Bring back GSoC 2019 tests:

  * [PR#59 - Merge by Mariano](https://github.com/PyAr/pyafipws/pull/59)

* Fixed GSoC unit tests issues:

  * [PR#60 - Fixed tests issues from previous PR#59](https://github.com/PyAr/pyafipws/pull/60)

* Added cassettes for tests from GSoC 2019:

  * [PR#63 - Cassettes for replaying network traffic in various tests](https://github.com/PyAr/pyafipws/pull/63)

* Python version issues fixed:

  * Fixed some failing and xfailing tests

    * [PR#64 - Fixed tests, version issues and registered custom  markers](https://github.com/PyAr/pyafipws/pull/64)

* Added support for code coverage:

  * added coverage configuration files and updated workflow file

    * [PR#67 - Added coverage support for tests](https://github.com/PyAr/pyafipws/pull/67)

* Fixed skipped tests:

  * fixed some more failing and xfailing tests

  * added **pytest-freezegun** support

    * [PR#68 - Skipped tests fixed](https://github.com/PyAr/pyafipws/pull/68)

* Added entry points:

  * converted scripts into console scripts

  * this allowed the services to be called by single words in the command line

    * [PR#69 - Entry Points](https://github.com/PyAr/pyafipws/pull/69)

* Increased code coverage for following scripts:

  * [PR#71 - pyfepdf.py](https://github.com/PyAr/pyafipws/pull/71)

  * [PR#72 - wsaa.py](https://github.com/PyAr/pyafipws/pull/72)

  * [PR#73 - wsbfev1.py](https://github.com/PyAr/pyafipws/pull/73)

  * [PR#74 - wscdc.py](https://github.com/PyAr/pyafipws/pull/74)

  * [PR#75 - wsct.py](https://github.com/PyAr/pyafipws/pull/75)

  * [PR#76 - wsfev1.py](https://github.com/PyAr/pyafipws/pull/76)

  * [PR#77 - wsfexv1.py](https://github.com/PyAr/pyafipws/pull/77)

  * [PR#78 - wslsp.py](https://github.com/PyAr/pyafipws/pull/78)

  * [PR#79 - wsltv.py](https://github.com/PyAr/pyafipws/pull/79)

  * [PR#80 - wslum.py](https://github.com/PyAr/pyafipws/pull/80)

  * [PR#81 - wsmtx.py](https://github.com/PyAr/pyafipws/pull/81)

  * [PR#82 - wsremcarne.py](https://github.com/PyAr/pyafipws/pull/82)

  * [PR#86 - rece1.py](https://github.com/PyAr/pyafipws/pull/86)

  * [PR#87 - receb1.py](https://github.com/PyAr/pyafipws/pull/87)

  * [PR#88 - recex1.py](https://github.com/PyAr/pyafipws/pull/88)

  * [PR#89 - recem.py](https://github.com/PyAr/pyafipws/pull/89)

  * [PR#94 - pyemail.py](https://github.com/PyAr/pyafipws/pull/94)

  * [PR#95 - pyi25.py](https://github.com/PyAr/pyafipws/pull/95)

  * [PR#96 - pyqr.py](https://github.com/PyAr/pyafipws/pull/96)

  * [PR#97 - ws_sr_padron.py](https://github.com/PyAr/pyafipws/pull/97)

**The final code coverage was increased upto 81%.**

---------------
## Work left out

* Support for dbf tables,xml,xls sheets 

* Code coverage for scripts in **formatos** directory

----------------
## Work done summary

* [main -> branch in which all work was done](https://github.com/PyAr/pyafipws/tree/main)

* [all generated issues](https://github.com/PyAr/pyafipws/issues?q=is%3Aissue+author%3Achazuttu+)

* [all commits into main](https://github.com/PyAr/pyafipws/commits/main)

* [all merged PRs](https://github.com/PyAr/pyafipws/pulls?q=is%3Aclosed+is%3Apr+is%3Amerged+author%3Achazuttu+)

* [Comparison of initial branch py3k with main](https://github.com/PyAr/pyafipws/compare/py3k...chazuttu:main)