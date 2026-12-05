---
layout: default
title: Flash a NuclearHazard SD Card From Image
description: Put the NuclearHazard timer image on a Micro SD card with Raspberry Pi Imager (recommended) or a direct image download, then restore your timer to a working, up-to-date state.
permalink: /troubleshooting/flash/
---
# Flash NuclearHazard SD Card From Image

This will erase all settings and data, but return your timer to a working, up-to-date state.

## Recommended: Raspberry Pi Imager (with the NuclearHazard image built in)

[Raspberry Pi Imager](https://www.raspberrypi.com/software/) version 2 or newer can pull the NuclearHazard image straight from the internet, and it lets you set up your own username, password, WiFi, and SSH while flashing - the timer boots fully configured, no setup scripts needed.

1. Install and open **Raspberry Pi Imager**.
2. Open its options menu and find **Content repository** (on a Mac it's under **APP OPTIONS**; on Windows it's in the menu at the top). Choose to **use a custom repository URL** and enter:

   `https://nuclearquads.com/os_list.json`

3. Click **CHOOSE OS** - **NuclearHazard 4.5.1** will now be in the list. Select it.
4. Click **CHOOSE SD CARD** and select your SD card (8GB or larger, do not select a system drive!).
5. When it asks to apply OS customization (or use the edit option in the popup), set:
   - **Hostname**: `rotorhazard` (recommended - gives you `http://rotorhazard.local`)
   - **Username / password**: anything you like - this becomes the timer's system account and your **SSH** login. RotorHazard's own web sign-in stays at its defaults (see [RotorHazard Usage](../rhusage/rhusage.md))
   - **SSH**: check this box - it is what enables password login, so without it you cannot SSH in with your chosen password
   - **WiFi**: your home network if you want, including the **WLAN country** - the timer joins it like stock Raspberry Pi OS would. Leave blank to have the Pi create a WiFi hotspot
   - **Locale / keyboard / Pi Connect**: leave at defaults unless you need them
6. Click **WRITE**, wait for it to finish, then put the card in the timer and power it on.

That's it. The first boot takes a minute or two longer than usual while the timer finishes setting itself up around your chosen username. The web page is at `http://rotorhazard.local` (the timer forwards port 80 to RotorHazard; `:5000` also works). With no WiFi configured (or when your saved network isn't in reach at the track) the timer brings up its own network: SSID **nuclear**, password **nuclearhazard** - join it from your phone or laptop and open `http://rotorhazard.local`.

### Direct download (no Pi Imager repository)

If you prefer to download the image file yourself:

[NuclearHazard 4.5.1 SD Card Image (nh451.img.xz)](https://github.com/NuclearQuads/nuclearquads.github.io/releases/download/RH4.5.1/nh451.img.xz)

Flash the `.img.xz` file as-is (no need to extract unless your tool errors). Note that Raspberry Pi Imager's **Use Custom** option does NOT offer the username/WiFi setup screens for a manually downloaded file - only the repository method above does. Plain flashers like [Etcher](https://etcher.balena.io/#download-etcher) cannot set a username either - the timer boots with SSH on but no account to log into. Use the repository method (steps 1-3 above) to get a fully configured card.

### How to flash with Etcher

- Connect your Pi SD card to your computer
- Install and open Etcher (On a Mac, open it from a Finder window by right clicking and selecting "open")
- Select "Flash from file"
- Browse for the downloaded SD card image and open it (No need to extract unless error)
- Select "Select target"
- Click the check box next to your SD card then click the "Select 1" button (Do not select a "system drive"!)
- Click the "Flash!" button
- Wait somewhere between 2-10 minutes for it to finish

If Etcher has an error about the image being corrupt, unzip it first, then flash from the extracted file

### Old Versions

<a href="https://drive.google.com/file/d/1-fwzUYVC9nuhw_Go3VViTwrTVT8x9p14/" target="_blank">Old: NuclearHazard 4.4.0 SD Card Image</a>

<a href="https://drive.google.com/file/d/1-0wvB4UB75ikpUQoiZs9ZyMAl8WBjb8d/view" target="_blank">Old: NuclearHazard 4.1.1 SD Card Image</a>

<a href="https://drive.google.com/file/d/1YLG11zD9N2XQsYEvpHgl5F2llO-r19B6/view" target="_blank">Old: NuclearHazard 4.2.1 SD Card Image</a>

<a href="https://github.com/NuclearQuads/nuclearquads.github.io/releases/download/RH4.3.0/nh430.img.zip" target="_blank">Old: NuclearHazard 4.3.0 SD Card Image</a>

I will create images for new RotorHazard releases as soon as I can.
