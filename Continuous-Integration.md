Some basic source tests are performed per commit on each open pull-request (not in draft mode) using [travis](https://travis-ci.com/) and [appveyor](https://www.appveyor.com/).
In addition, if you need to launch more extensive tests you can launch the following tests (each test include the previous ones):

### Source Tests [linux|mac|windows]

This test is always triggered, it contains all the tests in the following folders:
  - https://github.com/omichel/webots/tree/develop/docs/tests
  - https://github.com/omichel/webots/tree/develop/tests

### Unit Tests [linux]

This test can be triggered by setting the commit message to `travis_unit` (or manually in travis with this key), it tests:
  - The complete compilation in debug mode.
  - The test suite (except the `speaker` test).
  - The ros compilation and complete test.
  - The `test_worlds_warnings.py` [not yet included]
  - The `update_all_worlds.py` [not yet included]

### Distribution Test [linux|mac]

This test can be triggered by setting the commit message to `travis_distrib` (or manually in travis with this key), it tests:
  - The creation of the package (complete compilation in distrib mode).

### Deployment [linux]

This test can be triggered by setting the commit message to `travis_deploy` (or manually in travis with this key):
  - Creates a pre-release on Github including all the packages created in the previous test (for all platforms).
