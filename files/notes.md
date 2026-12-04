---
layout: default
sitemap: false
---
Pinout (GPIO numbers)
2 SDA to INA219
3 SDA to INA219
4 Fan Enable
17 Reset STM
27 Boot0 STM
10 LED Strip (MOSI)
9 ESP UART TX
11 ESP RTS
19 Power button
26 Power LED
14 TX to STM
15 RX to STM
24 STM PB0
25 PCB Resistor
8 ESP UART RX
16 ESP Boot

Testing List (Try on Pi Zero 2, Pi 3, Pi 4, Pi 5)
  RXs give RSSI and change channel
  LED strip works
  ESP backpack works (Pi 4 only)
  Power sensor works
  Fan works
  NuclearHazard wifi works
  Home wifi works

Make NuclearHazard image (v4.5.1, current method - build script lives on llpc at ~/nh-image-build/build_nhimage.sh):
  base = latest official Raspberry Pi OS Lite 64-bit (arm64) .img.xz from raspberrypi.org - verify its sha256 first
  the script does everything, resume-safe (stage markers inside the image at /opt/nh/stage-apt, stage-pip):
    expand rootfs to 7G, delete the factory 'pi' user (keeps cloud-init-rpi so Pi Imager customization still works)
    chroot via qemu-user-static: apt installs, RotorHazard to /opt/RotorHazard (pinned version), python venv (--system-site-packages) + pip deps
    bakes config template (LED_COUNT 100, hue/sat, timerName, GPIO 19 shutdown) at /opt/nh/config-template.json
    first boot (nhfirstboot.service): finds the first human user (uid>=1000), writes rotorhazard.service drop-in
      (User) + /etc/default/rotorhazard, seeds ~/rh-data (owned by the user!) and ~/wifi_config.txt; internal
      'rhserver' fallback user only when no human user exists; rotorhazard.service Requires=nhfirstboot
    hotspot.service (nuclear/NuclearHazard AP fallback), udev node-perms, tty disable, config.txt/cmdline tidy
    pishrink -a, then xz -9 -T2 (do NOT use -T$(nproc): OOM-killed on a busy machine)
    once hashed, do NOT mount the raw image again - mounting dirties the ext4 superblock and changes the
      image's sha256; verify artifacts with `xz -dc nh451.img.xz | sha256sum` against the json instead
  release:
    gh release create RH<ver> nh451.img.xz -R NuclearQuads/nuclearquads.github.io
    regenerate os_list.json with ~/nh-image-build/make_os_list.sh (real sizes + sha256s of the final files),
      devices block copied from the official os_list_imagingutility_v4.json; commit at repo root
    update the version/links in flash.md; verify every curl link uses -sL (CNAME redirects!)
  test before publishing: flash to a card, first boot, check rotorhazard.service runs as the chosen user,
    RH serves, 1 RX node seen, hotspot + RH admin defaults work

SD Card Testing:
  sudo apt update && sudo apt install agnostics -y
  sh /usr/share/agnostics/sdtest.sh

  Pi 5
    PNY Elite A1 Blue
      Sequential write speed 21905 KB/sec (target 10000) - PASS
      Random write speed 635 IOPS (target 500) - PASS
      Random read speed 2124 IOPS (target 1500) - PASS
    PNY Elite A1 Orange
      Sequential write speed 21832 KB/sec (target 10000) - PASS
      Random write speed 648 IOPS (target 500) - PASS
      Random read speed 2120 IOPS (target 1500) - PASS
    
