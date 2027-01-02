Changelog
=========

Here you can see the full list of changes between each aerofiles release.

aerofiles v1.5.7, 2027-01-02
----------------------------
* aixm/aixm-to-openair: fix for f-strings (PEP 701) requires 3.12, so
  AIXM still compatible with python 3.7 (all other 2.7/3.x).
* openair/reader: removed dateutil for AA as reported in
  https://github.com/Turbo87/aerofiles/issues/386

aerofiles v1.5.6, 2026-09-23
----------------------------
* aixm: extended for TimeSheet
* openair: command line reader prints records as JSON instead of pprint
* openair: fix JSON output of datetime values
* openair/writer: do not bail out when AN is missing
* seeyou: accept runway lengths in feet
* seeyou: accept US military radio frequencies (200 and 300 MHz bands)
* seeyou: do not discard a CUP file over an unknown observation zone key
  (SpeedStyle, MaxAlt); skip what the reader does not model instead
* seeyou: read Line, Move and Reduce as the booleans they are, instead of
  raising when they are set to 0
* seeyou: reject a runway direction outside 0-360 degrees, the field being
  a heading rather than a runway designator
* docs: cite the current CUP specification editions and give an archived
  copy of each

aerofiles v1.5.5, 2026-03-26
----------------------------
* no changes to v1.5.4, re-done because pypy publish failed

aerofiles v1.5.4, 2026-03-26
----------------------------
* no changes to v1.5.3, re-done because pypy publish failed

aerofiles v1.5.3, 2026-03-26
----------------------------
* no changes to v1.5.2, re-done because pypy publish failed

aerofiles v1.5.2, 2026-03-26
----------------------------
* no changes to v1.5.1, re-done because pypy publish failed

aerofiles v1.5.1, 2026-03-26
----------------------------
* openair: add "AA" (activation times) handling
* openair: AN is now optional and does not start a new record
  
aerofiles v1.5.0, 2025-07-10
----------------------------
* AIXM airspace reader.
* AIXM to openair converter
* "make lint-fix" for autopep8 and applied to all sources

aerofiles v1.4.3, 2025-06-23
----------------------------
* openair/writer: skip duplicate DP entries
* igc/reader: fix I record with offset > 99 (sylvainvdm)

aerofiles v1.4.2, 2025-05-12
----------------------------
* igc/reader: ignore invalid extensions in B record

aerofiles v1.4.1, 2025-03-07
----------------------------
* igc/reader: fix for timezone not being able for deepcopy

aerofiles v1.4.0, 2024-09-13
----------------------------
* igc/reader: fix for HFTZN to handle timezone that is not integer
* igc/reader: add "datetime" and "datetime_local" to fix_records to
  deal with UTC and local time correctly. Please read "How
  to read an IGC file" for a detailed explanation.
* igc/reader: added flag "skip_duplicates" to remove B records with
  identical time.
* improved documentation for IGC
  
aerofiles v1.3.1, 2024-08-12
----------------------------
* messed up v1.3.0 deployment. Redeploy as v1.3.1 without any changes.

aerofiles v1.3.0, 2024-08-12
----------------------------
* openair/writer: first implementation of type "airspace". Others are missing
* openair: implement extended openair format
* openair: various smaller bug fixes

aerofiles v1.2.1
----------------
* seeyou/writer: fix in writer to use ";" as delimiter for pics


aerofiles v1.2.0
----------------
* seeyou: handle newer file formats including rwwidth, userdata and pics.


aerofiles v1.1.1
----------------

* v1.1.0 failed to be published because of wrong GitHub action. Fixed


aerofiles v1.1.0
----------------

* IGC/writer: added long_option "RECEIVER" to be compliant with newest spec
* IGC/reader: allow all H-records to be in short or long format
* OpenAir/reader: Added "lineno" to all elements to reference source line


aerofiles v1.0.0
----------------

* fix decode_date bug in igc.reader
* remove python2.6 and python3.3 support


aerofiles v0.4.1
----------------

* fix extensions in IGC file fix record
* remove igc line limit


aerofiles v0.4
--------------

* IGC file reader
* Expanded SeeYou reader with task reading


aerofiles v0.3
--------------

* OpenAir airspace file reader
* Fixed encoding issues in SeeYou/XCSoar file writers


aerofiles v0.2
--------------

* SeeYou CUP file writer
* XCSoar task file writer
* Flarm configuration file writer


aerofiles v0.1.1
----------------

* Fixed missing README.rst in source distribution


aerofiles v0.1
--------------

First public preview release

* SeeYou CUP file reader
* WELT2000 file reader
* IGC file writer
