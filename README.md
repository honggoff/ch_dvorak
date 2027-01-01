# Patches for Swiss Dvorak Keyboard Layout

This repository contains patches to the xkb configurtion files that define the keyboard layouts available in the X server. They add a variant called 'dvorak' to the swiss german keyboard layout. This is my own adaptation of the german dvorak layout to the peculiarities of the standard swiss german layout.

# Install for single user

    cd ubuntu/single-user
    mkdir -p ~/.config/xkb/symbols
    cp ch_dvorak ~/.config/xkb/symbols
    mkdir -p ~/.config/xkb/rules
    cp evdev.xml ~/.config/xkb/rules

## Test

    xkbcli compile-keymap     --layout ch_dvorak     --test

# Old approach

## Create a Patch for a new Ubuntu Version

```shell
old_version=15.04
new_version=16.04
srcdir=$PWD

cd ubuntu
mkdir -p ${new_version}/orig
cd ${new_version}

cd /usr/share/
cp -r --parents xkeyboard-config-2/ ${srcdir}/ubuntu/${new_version}/orig/
cd -
cp -r orig new
cd new
patch --no-backup-if-mismatch -p1 < ../../${old_version}/dvorak.patch
# fix things if the old patch did not apply
cd ..
diff -urN --no-dereference orig/ new/ > dvorak.patch
```

## Apply an existing Patch to your Installation

```shell
cd /usr/share
sudo patch -p1 < ${srcdir}/ubuntu/${new_version}/dvorak.patch
```
