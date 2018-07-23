How to use the Freedom U SDK in Fedora 28
=========================================

The steps involved are as follows. This brings the *buildroot*
submodule up to date, so that it works with the tools in Fedora 28.

Prepare
-------

Obtain all of the packages needed for building on Fedora 28.

```
$ sudo dnf install autoconf automake bash bc binutils bison bzip2 \
    ccache cpio curl file flex gawk gcc gcc-c++ gdisk git \
    glibc-devel gmp-devel gperf gzip libmpc-devel libtool make \
    mpfr-devel ncurses-devel openssl-devel patch patchutils perl \
    python rsync screen sed tar texinfo unzip vim-common which \
    zlib-devel
```

*Note*: these are my best approximation to the Ubuntu 16.04 packages
required for the SDK as provided, plus the packages required for
*buildroot* below. The surprise to me was `vim-common`, which contains
the cli program `xxd` used for hex-ifying the built image at the last
step. I'm an *emacs* guy, so installing any part of vim would be
unusual for me. Some of these may not be needed.

Clone the repository
--------------------

```
$ git clone https://github.com/sifive/freedom-u-sdk.git
$ cd freedom-u-sdk
$ git submodule update --init --recursive
```

Replace *buildroot* submodule
-----------------------------

This is a bit tricky, because it's replacing an existing submodule with a new version that
has the freedom-sdk changes rebased on the latest buildroot version. The prior version
doesn't work on Fedora 28 at all. `git submodule` doesn't make this easy to do (at least
I found it quirky).

- first remove *buildroot* submodule

1. edit .gitmodules file and remove section for buildroot submodule.
2. edit .git/config file and remove section for buildroot submodule.
3. run `git rm --cached buildroot
4. remove the directory structure for buildroot and sync remaining submodules:
```
$ rm -rf buildroot
$ rm -rf .git/modules/buildroot
$ git submodule sync
```
5. commit the changes
```
$ git commit -a -m "edited git files for buildroot subproject"
````
6. Add the replacement buildroot submodule and update it
```
$ git submodule add https://github.com/dpreed/buildroot.git
$ git submodule update --recursive --init buildroot
```

Fix the buildroot configuration file to eliminate out-of-date option
--------------------------------------------------------------------

The options for buiildroot have changed, so the SDK project's desired configuration
needs to be tweaked before the build.

1. edit `conf/buildroot_initramfs_config` and remove line `BR2_PACKAGE_HOST_MKE2IMG=y`.
2. commit this change
```
$ git commit -a -m "edited file that configures buildroot"
```

Build the system
----------------

```
$ unset RISCV
$ make
```
