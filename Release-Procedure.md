# Pre-release tasks

0. Nominate a **Release Leader**, this leader should:
   - Make sure to understand the availabilities of everyone for the release.
   - Create the Github milestone for the next release.
   - Assign remaining issues.
   - Assign testing OS for the QA tests.
   - Create the QA issue based on this template: https://github.com/cyberbotics/webots/issues/1164
   - Make sure that the release procedure is followed.
   - Make sure that everything is ready before the actual release (blog post, announcement, etc.).
   - Know during the whole release process at any time who is doing what.
   - At least every day:
      - Check the progress of everyone.
      - Report overall release status to the whole team.
      - Re-assign remaining issues depending on progress.
1. Write a blog post announcing the new release, see this [example](https://cyberbotics.com/doc/blog/Webots-2019-a-release), the newsletter and twitter/Discord/etc. announcement.
2. Make sure that all the [remaining issues](https://github.com/cyberbotics/webots/issues) corresponding to the release milestone are well sorted according to these rules:
    - Regressions and other important issues such as crashes should be fixed for the next release.
    - Depending on the urgency to release, eventually postpone the other issues and create new milestones.
3. Update the doc with `docs/guide/generate_objects_doc.py` and `docs/generate_thumbnails.py`.
4. Update all the worlds using `src/packaging/update_all_worlds.py`.
5. Make sure no released worlds produce unwanted warning by running the `tests/manual_tests/test_worlds_warnings.py` script (may take a long time).
6. If new robots/simulations are available, eventually improve the guided tour.
7. **while (issues are reported)**
    1. Fix every [remaining issues](https://github.com/cyberbotics/webots/issues) having the corresponding milestone (eventually postpone the resolution of minor and the non-regressions issues)
    2. Sort ChangeLog entries in order of importance.
    3. Create and merge a PR:
        - to regenerate the automatically generated files (doc and translation files)
        - to update the release date in the change log
        - [optional]: run src/bin/new_version_file_headers.sh to make sure that all the WBT, WBO, and PROTO headers are up-to-date with the current version
        - [optional]: run https://github.com/omichel/cyberbotics/blob/master/bin/upload_wwi_files_to_ftp.sh with the current major version as argument to update the files needed for the web simulation
    4. Create the package (cf. section below) and share it with testers.
    5. Perform the QA test preferably on a clean computer.

## Create the package

Merge the release branch with master branch.

First clear the Travis cache for all branches: https://travis-ci.com/cyberbotics/webots/caches
Then, create a tag with the last commit on the Webots repository. Example:
```
cd ~/develop/webots
git checkout master
git pull origin master
git tag -a R2018a -m "Webots R2018a"
git push origin R2018a
```

Travis will then create the packages and upload them to a new release.
Alternatively, you can create the package yourself:

```
cd ~/webots
make clean
make distrib -jX
# the package is generated into `~/distribution/`.
```

### snap package

The snap package should be created from the [webots-snap](https://github.com/cyberbotics/webots-snap) repo:
```
cd ~/webots-snap
snapcraft
```

Once created, the snap package may be installed and tested locally:

```
snap install webots_R2019b-rev1_amd64.snap --dangerous
```

Then, it should be uploaded to the [snap store](https://snapcraft.io):

```
snapcraft login cyberbotics
snapcraft push webots_R2019b-rev1_amd64.snap
```

Once uploaded on [snapcraft.io](https://snapcraft.io), it should be published in the release-candidate channel for QA testing. QA testing should happen on the latest LTS Ubuntu release, as well as on other Linux distributions: Fedora, ArchLinux, Mint, OpenSuse, etc. 


# Release tasks

1. Upload all the installer files to a GitHub release (if not done by Travis).
2. @omichel: Update Cyberbotics's web site: go to `/home/michel/develop/webots/` and run `git fetch`, `git checkout master`, `git pull`, `git submodule update`, `git status`. Everything should be clean. Get root `sudo su -`, `cd /home/michel/src/bin/` and `./publish.sh <new-version> <old-version>`.
3. Publish the snap package on the release channel on [snapcraft.io](https://snapcraft.io).


# Post-release tasks

1. Switch the Github tag from `draft` to `release`.
2. Close the corresponding Github milestone.
3. Announce the release on Twitter/Discord/LinkedIn
4. Announce the release privately to the users waiting for it.
5. Update Wikipedia (at least the release): https://en.wikipedia.org/wiki/Webots

Supplementary tasks in case of a In case of a major release:
1. Announce the release on the robotics-worldwide and euron-dist mailing lists.
2. Announce the release on the blog.
3. Announce the release on the newsletter.
