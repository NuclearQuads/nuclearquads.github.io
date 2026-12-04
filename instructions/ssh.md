---
layout: default
title: SSH Access to NuclearHazard Timers
description: Connect to a NuclearHazard timer's Raspberry Pi over SSH using PuTTY on Windows or Terminal on macOS and Linux.
permalink: /instructions/ssh/
---

# Connecting to Raspberry Pi via SSH

On the pre-built 4.5.1-and-newer image, log in with the username and password **you** chose in Raspberry Pi Imager (there is no default SSH account). The instructions below apply to older images and script-based installs.

## Windows (using PuTTY)

1. Download <a href="https://www.putty.org/" target="_blank">PuTTY</a> (You'll probably want the 64-bit x86 version on the downloads page)
2. Launch PuTTY
3. Enter connection details:
   - Host Name: `rotorhazard.local` or `10.42.0.1`
   - Port: `22`
   - Connection type: `SSH`
4. Click "Open"
5. When prompted:
   - Username: `nuclear` or `NuclearHazard` for older versions
   - Password: `nuclearhazard`

## macOS/Linux (using Terminal)

1. Open Terminal
2. Connect using command:
```bash
ssh nuclear@rotorhazard.local
```
Or using IP:
```bash
ssh nuclear@10.42.0.1
```
Replace `nuclear` with `NuclearHazard` for older versions

3. Type `yes` if asked about fingerprint
4. Enter password when prompted: `nuclearhazard`
