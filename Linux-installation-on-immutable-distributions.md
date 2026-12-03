# Linux installation on immutable distributions

On immutable (also called atomic) Linux distributions, the system files are read-only, so the [Linux installation](Linux-installation) procedure can't install the build dependencies on the host.
Instead, the `scripts/install/atomic_build_env.sh` script creates a [Distrobox](https://distrobox.it) container named `webots-dev`, based on Ubuntu 26.04, and installs the dependencies in it.
You then build and run Webots inside this container.
Your home directory is shared with the container, so the Webots folder is the same inside and outside of it.

*Note:* on a regular Linux distribution, follow the [Linux installation](Linux-installation) page instead.

## Supported Systems

The script runs on:
- rpm-ostree and bootc based systems: Fedora Atomic desktops (Silverblue, Kinoite, Sway Atomic, Budgie Atomic, ...) and Universal Blue images (Bazzite, Bluefin, Aurora, ...),
- SteamOS 3.x.

It was tested on Bazzite 45 NVIDIA Edition, Fedora Silverblue 45 and SteamOS 3.9.5.

Other immutable distributions, such as openSUSE Aeon or Vanilla OS, are not detected by the script, which stops with "This script is intended for atomic/immutable OSes only".
If Distrobox is available on such a system, you can set up the container by hand from the Webots folder, and then continue with [Build Webots](#build-webots):

```
distrobox create --name webots-dev --image docker.io/library/ubuntu:26.04
distrobox enter webots-dev -- sudo scripts/install/linux_compilation_dependencies.sh
```

These systems haven't been tested.

## Install Distrobox

Check whether Distrobox is installed:

```
distrobox version
```

- SteamOS 3.5 and later, Bazzite, Bluefin and Aurora come with Distrobox.
- Fedora Atomic desktops (Silverblue, Kinoite, ...) come with Toolbx, not Distrobox. Install Distrobox with the following command, then restart your computer:

```
rpm-ostree install distrobox
```

- On other systems, follow the [Distrobox installation instructions](https://distrobox.it/#installation).

## Clone the Github Repository

Clone the repository with its submodules, somewhere in your home directory:

```
git clone --recurse-submodules -j8 https://github.com/cyberbotics/webots.git
cd webots
```

If you cloned without `--recurse-submodules`, initialize the submodules:

```
git submodule update --init
```

*Note:* to contribute to Webots, clone your own fork instead, and set up Git as described in [Linux installation](Linux-installation#clone-the-github-repository) and [Git workflow](Git-workflow).

## Set Up the Build Environment

From the Webots folder, run the following script as a regular user (not with `sudo`):

```
scripts/install/atomic_build_env.sh
```

The script creates the `webots-dev` container if it doesn't exist yet, and installs the compilation and runtime dependencies in it.
The first run downloads the Ubuntu image and the packages, which takes a while.
You can run it again later, for example to install new dependencies after updating Webots: it reuses the existing container.

Two environment variables change the defaults of the script:
- `WEBOTS_CONTAINER_NAME`: name of the container (default: `webots-dev`). If you change it, use the same name in the commands below.
- `WEBOTS_CONTAINER_IMAGE`: image the container is created from (default: `docker.io/library/ubuntu:26.04`). Use one of the Ubuntu LTS releases supported by the dependency scripts (22.04, 24.04 or 26.04). It only applies when the container is created.

## Install Optional Dependencies [ optional ]

The other dependency scripts in `scripts/install` run inside the container in the same way, for example:

```
distrobox enter webots-dev -- sudo scripts/install/linux_optional_compilation_dependencies.sh
```

See [Linux Optional Dependencies](Linux-Optional-Dependencies) for what they provide.

## Build Webots

From the Webots folder:

```
distrobox enter webots-dev -- make -j$(nproc)
```

Distrobox runs the command in the current folder, so the other `make` targets described in [Linux installation](Linux-installation#build-webots) work the same way, for example `distrobox enter webots-dev -- make help`.

## Run Webots

From the Webots folder:

```
distrobox enter webots-dev -- ./webots
```

Webots runs inside the container, which has the libraries it needs, and opens its window on your desktop.

*Note:* running `./webots` directly on the host isn't supported, because the libraries Webots depends on are only installed in the container.
It may work on some systems, but it can break after any system or container update.

## Troubleshooting

### The 3D View Is Black or Doesn't Render Correctly

Update your system first: on SteamOS, such a rendering problem went away after a system update.
To check whether the problem comes from the graphics driver, start Webots with software rendering:

```
distrobox enter webots-dev -- env LIBGL_ALWAYS_SOFTWARE=1 ./webots
```

Software rendering is much slower, so only use it as a temporary workaround.

### NVIDIA Graphics Card

On hosts with the proprietary NVIDIA driver, a container created without the `--nvidia` option doesn't use the host's driver, so Webots may fall back to software rendering and be very slow.
In that case, recreate the container with the NVIDIA integration and install the dependencies again:

```
distrobox rm webots-dev
distrobox create --nvidia --name webots-dev --image docker.io/library/ubuntu:26.04
scripts/install/atomic_build_env.sh
```

You don't need to rebuild Webots: the build is stored in your Webots folder, not in the container.

### Starting Over

To delete the container and set it up again from scratch:

```
distrobox rm webots-dev
scripts/install/atomic_build_env.sh
```