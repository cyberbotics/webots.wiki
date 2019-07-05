Some basic source tests are performed per commit on each open pull-request using [travis](https://travis-ci.com/) and [appveyor](https://www.appveyor.com/). Only the modified source files (with respect to the target branch) are tested.
In addition, if you need to launch more extensive tests you can launch the following tests manually (each test include the previous ones, except if the keyword ends with `_only`):

## Travis (Linux and macOS)

### Source Tests [linux|mac]

This test is always triggered, it contains all the tests in the following folders:
  - https://github.com/omichel/webots/tree/develop/docs/tests
  - https://github.com/omichel/webots/tree/develop/tests

### Unit Tests [linux]

This test can be triggered by setting the commit message to `travis_unit` or `travis_unit_only` (or manually in travis with this key), it tests:
  - The complete compilation in debug mode.
  - The test suite (except the `speaker` test).
  - The ros compilation and complete test.

### Distribution Test [linux|mac]

This test can be triggered by setting the commit message to `travis_distrib` or `travis_distrib_only` (or manually in travis with this key), it tests:
  - The creation of the package (complete compilation in distrib mode).

### Create a Draft Release [linux|mac]

It is possible to create a draft release from any branch by tagging the desired commit (see the [release procedure](/omichel/webots/wiki/Release-Procedure#create-the-package) for more information).
