This page explains how to recompile the [libssh](https://www.libssh.org/) and [libzip](https://libzip.org/) dependencies on every platforms.
[libssh](https://www.libssh.org/) and [libzip](https://libzip.org/) are not used directly by Webots but are distributed with Webots and are used by several controllers requiring to create zip archives and ssh connections.

# Windows

On Windows, libssh and libzip are provided as MSYS2 pacman packages and are automatically installed when installing the msys dependencies.

# Linux

On Linux, libssh and libzip are also provided as packages called `libssh-dev` and `libzip-dev` and are automatically installed when installing the required packages.

# Mac

You need to have python 2.7, cmake, git and perl (Windows: see http://strawberryperl.com/)

``` shell
python ~/develop/webots/src/install_scripts/zlib_installer.py --install
```

``` shell
python ~/develop/webots/src/install_scripts/libssh_installer.py --install
python ~/develop/webots/src/install_scripts/libzip_installer.py --install
```

## Package creation

```
cd ~/develop/webots
tar -cvSjf libssh.tar.bz2 include/libssh/libssh/*.h lib/*ssh.*
tar -cvSjf libzip.tar.bz2 include/libzip/*.h lib/*zip.*
```
