# U-Boot-2013.04 build instructions

## Fetch the code and create a working branch

    git clone https://github.com/baltoboard/u-boot-2013.04.git
    git checkout -b my_working_branch remotes/origin/u-boot-2013.04_baltoboard
    cd u-boot-2013.04

## Setup build environment

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabihf-

## Configure and make

    make balto_config
    make
