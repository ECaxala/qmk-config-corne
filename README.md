# QMK Config Corne

Custom keymap for the Corne (crkbd) split keyboard.

## Setup

Install QMK CLI and clone the firmware:

```shell
brew install qmk/qmk/qmk
qmk setup -H ~/qmk_firmware
```

If `avr-gcc` is installed but not found, link it:

```shell
brew link avr-gcc@12 --force
```

Verify with `qmk doctor`.

## Install Keymap

```shell
cd ~/qmk_firmware/keyboards/crkbd/keymaps
git clone git@github.com:ECaxala/qmk-config-corne.git evandro
```

## Build

```shell
qmk compile -kb crkbd/rev1 -km evandro
```

## Flash

Put the keyboard into bootloader mode (double-tap reset button), then:

```shell
qmk flash -kb crkbd/rev1 -km evandro
```

The same firmware is used for both halves. Flash each half separately — connect one side via USB, flash, then repeat for the other.
