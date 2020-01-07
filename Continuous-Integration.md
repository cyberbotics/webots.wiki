Some basic source tests are performed per commit on each open pull-request using [travis](https://travis-ci.com/) and [appveyor](https://www.appveyor.com/). Only the modified source files (with respect to the target branch) are tested.
In addition, if you need to launch more extensive tests you can launch the following tests:

***

## Travis (Linux and macOS)

To start manually the tests, go to [travis](https://travis-ci.com/), login and click on "More options / Trigger Build" menu item. 

Each test includes the previous ones, except if the keyword ends with `_only`.

### Source Tests (Ubuntu 16.04 with Python 3.7)

This test is always triggered, it contains all the tests in the following folders (applied only to the modified files):
  - https://github.com/cyberbotics/webots/tree/develop/docs/tests
  - https://github.com/cyberbotics/webots/tree/develop/tests


### Source Tests Complete (Ubuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

This test can be triggered by setting the commit message to `travis_sources` (or manually in travis with this key), it contains all the tests in the following folders (applied on all the files of the repository):
  - https://github.com/cyberbotics/webots/tree/develop/docs/tests
  - https://github.com/cyberbotics/webots/tree/develop/tests

### Unit Tests (Ubuntu 16.04 with Python 3.7)

This test can be triggered by setting the commit message to `travis_unit` or `travis_unit_only` (or manually in travis with this key), it tests:
  - The complete compilation (`make debug` mode).
  - The test suite (except the `speaker` test).
  - The ros compilation and complete test.

### Release/Distribution Test (Ubuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

This test can be triggered by setting the commit message to `travis_distrib` or `travis_distrib_only` (or manually in travis with this key), it tests:
  - The creation of the package (complete compilation in `make distrib` mode).
  - The creation of a pre-release release on GitHub and the upload of the packages (use `travis_release` or `travis_release_only` instead to avoid this step).

### Create a Draft Release (Ubuntu 16.04 / 18.04 with Python 2.7 / 3.7, macOS)

It is possible to create a draft release from any branch by tagging the desired commit (see the [release procedure](/cyberbotics/webots/wiki/Release-Procedure#create-the-package) for more information).

### Run a Travis-like environment

To run a Travis-like environment, see [Docker](/cyberbotics/webots/wiki/Docker).

## AppVeyor (Windows)

The AppVeyor GUI settings has a number of projects configured for Webots. Each project can be launched automatically (scheduled builds or push events) or manually from the AppVeyor GUI.

## webots-test-sources

Launched on every push event, uses the `.appveyor.yml` configuration file and simply tests the source files modified in the corresponding pull request.

## webots-test-sources-develop

Launched every night to perform a full source test on the develop branch. It uses the ` .appveyor-test-sources-scheduled.yml` configuration file.

## webots-test-sources-master

Launched every night to perform a full source test on the master branch. It uses the ` .appveyor-test-sources-scheduled.yml` configuration file.

## webots-tag

Launched only on a tag push event. It creates a release and uploads it to GitHub Releases. It uses the `.appveyor-build-tag.yml` configuration file.

## webots-nightly-master

Launched every night. It creates a release from the current `master` branch and uploads it to GitHub Releases. It uses the `.appveyor-build.yml` configuration file.

## webots-nightly-develop

Launched every night. It creates a release from the current `develop` branch and uploads it to GitHub Releases. It uses the `.appveyor-build.yml` configuration file.

## webots-test-suite-master [not yet implemented]

Launched every night to perform the test suite on the master nightly build.

## webots-test-suite-develop [not yet implemented]

Launched every night to perform the test suite on the develop nightly build.