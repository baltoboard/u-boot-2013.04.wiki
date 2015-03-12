# U-Boot-2013.04 build instructions

## Fetch the code and create a working branch

    git clone https://github.com/baltoboard/u-boot-2013.04.git
    cd u-boot-2013.04
    git checkout -b my_working_branch remotes/origin/u-boot-2013.04_baltoboard

## Setup build environment
Ensure to have an ARM gnueabi gcc cross-compiler version lower than 4.8.0 or greater than 4.8.2 (ref: <https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/commit/?id=7fc150543c73de71859631c8a6b17e3067fe7617>).

And finally:

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabihf-

## Configure and make

    make balto_config
    make
