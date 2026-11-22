Change Log
==========

All notable changes to the TemplatePanel will be documented in this file.

[1.2.6] 2026-11-22
------------------

* fd998ba - Read data-confirm via attr() instead of the stale data() cache
* 0987d04 - Bump jquery from 3.3.1 to 3.5.0
* f48f3ec - Commit package-lock.json for reproducible installs, use npm ci in CI
* 0b5c07f - Fix CI: use npm install instead of npm ci (no committed lockfile)
* 6666b20 - Add Jest test suite and GitHub Actions CI


[1.2.5] 2026-10-25
------------------

* e13e61e - Use indexed for loop instead of for...in when appending extra params to FormData
* 275b478 - Added missing semicolon
* 2c6c5e5 - Build hidden form via jQuery attr() instead of HTML string concatenation
* d4416c6 - Use strict equality (===) to comply with eqeqeq lint rule


[1.2.4] 2026-10-24
------------------

* 1ab3488 - data-href attribute, when present, is used instead of href


[1.2.3] 2024-02-23
------------------

* 8160bcc - Links with the attribute data-method="get" are handled properly


[1.2.2] 2019-10-02
------------------

- The first parameter of method handleRemote() can also be an jQuery object

[1.2.1] 2019-09-20
------------------

- Handling of click on "form[data-remote] button=[type='submit']" improved

[1.2.0] 2019-09-16
------------------

- In remote forms the FormData is used and so files upload are possible

[1.1.1] 2018-11-11
------------------

[1.1.0] 2016-04-22
------------------

[1.0.1] 2015-08-14
------------------

[1.0.0] 2015-06-21
------------------

- First official release

