## Release Procedure

## Pre-release tasks

1. Write a blog post announcing the new release, see this [example](https://cyberbotics.com/doc/blog/Webots-2019-a-release).
2. Make sure that all the [remaining issues](https://github.com/omichel/webots/issues) corresponding to the release milestone are well sorted according to this rules:
  - Regressions and other important issues such as crashes should be fixed for the next release
  - Depending on the urgency to release, eventually postpone the other issues and create new milestones.
3. Update all the worlds using `src/packaging/update_all_worlds.py`.
4. Make sure no released worlds produce unwanted warning by running the `tests/manual_tests/test_worlds_warnings.py` script (may take a long time).
5. @Olivier: Reset the [QA test](https://www.cyberbotics.com/task_manager/quality_assurance.php):
6. **while (issues are reported)**
    1. Fix every [remaining issues](https://github.com/omichel/webots/issues) having the corresponding milestone (eventually postpone the resolution of minor and the non-regressions issues)
    2. Sort ChangeLog entries in order of importance.
    3. Create and merge a PR:
        - to regenerate the automatically generated files (doc and translation files)
        - to update the release date in the change log
        - [optional]: run src/bin/new_version_file_headers.sh to make sure that all the WBT, WBO, and PROTO headers are up-to-date with the current version
        - [optional]: run src/bin/upload_doc_files_to_ftp.sh to update the files needed for the web documentation
    3. webots-doc: Merge the pending branch specific to a version if any into master.
    4. Create the package (cf. section below) and share it with testers.
    5. Perform the QA test preferably on a clean computer.

### Create the package

```
cd develop/webots
make clean
make distrib -jX
# the package is generated into `~/distribution/`.
```


## Release tasks

1. Tag the last commit on the Webots repository. Example:
```
cd ~/develop/webots
git checkout master
git pull origin master
git tag -a R2018a -m "Webots R2018a"
git push origin R2018a
```
2. Merge the current version doc branch (e.g. `update-webots-R2018a`) into the webots-doc@master.
3. Tag the webots-doc repository with the release name, e.g., R2018a, on the master branch.
4. Upload all the installer files to the web server in the `/var/www/archive/[windows|linux|mac]` folder.
5. Go to `/home/michel/develop/webots/` and run `git fetch`, `git checkout master`, `git pull`, `git submodule update`, `git status`. Everything should be clean.
6. Get root `sudo su -`, `cd /home/michel/src/bin/` and `./publish.sh <new-version> <old-version>`.

## Post-release tasks

1. Close the corresponding Github milestone
2. Announce the release on the blog.
3. Announce the release on Twitter.
4. Announce the release (if major release) on the robotics-worldwide and euron-dist mailing lists.
5. Announce the release privately to the users waiting for it
6. Update Wikipedia (at least the release): https://en.wikipedia.org/wiki/Webots
