# Wisp

Logs laboratory instruments over serial and USB-serial connections, on Windows 11. It comes with the Ohaus Pioneer PX scale, the Hanna HI 5522 meter and the Ultrospec 2100 pro spectrophotometer; others with simple text commands can be added.

This repository holds the finished program and the file that Scoop needs.

## Install with Scoop

In PowerShell. Scoop (https://scoop.sh) and Git are needed:

    scoop install git
    scoop bucket add wisp https://github.com/schudelg/wisp-releases
    scoop install wisp

Wisp is then in the Start menu.

## Update

Close Wisp first:

    scoop update
    scoop update wisp

To go back to the version before: `scoop reset wisp@VERSION`.

## Without Scoop

Download the zip from [Releases](https://github.com/schudelg/wisp-releases/releases), unzip it, and run `Wisp.bat`. Nothing is installed.

## Your data

Logs and settings are in `%APPDATA%\Wisp`. Updating or removing the program does not touch them. When a new version has to change the log database, it first puts a copy beside it.

## Licenses

Wisp is private software: all rights reserved, see `LICENSE.txt`. Being able to download it gives no permission to use, copy, change or distribute it.

The other programs and libraries inside are listed in `licenses\THIRD-PARTY.txt` in the zip.
