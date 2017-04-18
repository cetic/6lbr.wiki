This procedure assumes that you already have a working OpenWRT build environment and that you are familiar with it. 6LBR can be included into the OpenWRT building process and either .ipk packages or full images can be created.

## 6LBR feed installation

To include 6LBR in the OpenWRT building process, a feed providing the 6LBR package must be added into the OpenWRT feed configuration.

If you don't have a feeds.conf file, copy the default one :

    cp feeds.conf.default feeds.conf

Then append the following line :

    src-git sixlbr https://github.com/cetic/6lbr-openwrt.git

If you do not specify a version, you will have the latest stable 6LBR, currently 1.4.1. You can specify @develop or @1.4.x to have the latest development version.

Once done, you need to synchronise the feed and update the package list :

    ./scripts/feeds update -a
    ./scripts/feeds install -a

## 6LBR Compilation

Once the feed is properly confugured, 6LBR build can be enabled using, for example, the following command :

    make menuconfig

6LBR itself must be enabled in the Network section, you can select 'M' to crate 6LBR as a package or 'Y' to include it into the generated firmware.

To compile the package, one can use the following command to build 6LBR and its dependencies :

    make package/6lbr/install
