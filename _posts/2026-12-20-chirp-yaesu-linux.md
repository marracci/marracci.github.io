---
layout: post
title: "USB Serial Connection Setup for Yaesu HT with CHIRP on Linux"
date: 2026-12-20 07:45:00 -0700
published: true
tags: [geek, ham radio]
author: B.J. Marraccini
image: /images/blog/chirp-yaesu-linux.png
image_alt: "CHIRP Linux Yaesu"
---

![sota-near-me interface](/images/blog/chirp-yaesu-linux.png)<br><br>


Continuing with my Linux adventures, I'm wanting to expand the capabilities of the my Lenovo PC to support amateur radio tools. I am in the process of designing an HF radio station here at home: my fixed VHF-UHF station is already built and runs great, and now with my General license in hand, I'm going to expand my shack to include HF capabilities. Part of my design is to utilize a Linux-based PC for station displays and logging, etc. The first part of that process is to add [CHIRP](https://chirpmyradio.com) for programming my radios. 

## Why won't CHIRP see my Yaesu HT on Linux?

Today, I installed CHIRP and connected my Yaesu Programming Cable so that I could clone my [Yaesu FT-65r](https://www.yaesu.com/product-detail.aspx?Model=FT-65R&CatName=VHF/UHF%20Handhelds) HT memories and frequencies locally. However, when I connected the cable to my HT and started the cloning process, nothing happened. What I found was that even though no new Linux drivers are needed for functionailty of the programming cable, the current user group permissions I have are not allowing me to use the dedicated USB port to request and receive data from the radios.

## Install CHIRP

I'm currently running Linux Mint 22.3 Cinnamon 64-bit. I used the on-board Software Manager application to install CHIRP. 

## Yaesu Programming Cable

The programming cable for my HT is [Yaesu's SCU-35](https://www.dxengineering.com/part/yaesu/scu-35/3949822). It is a USB-to-serial cable with a *Prolific PL2303 USB-to-serial* chip. It is supported by the unmodified drivers USB in Windows and Linux. The cable uses 3.3 V voltage levels and is a two-wire cable, with GND on one wire and TxD and RxD wired together on the other wire. It plugs into the radio's "MIC" jack using a 2.5mm TRS plug. This cable, by the way, worked great on my MacBook Pro without any additional configuration required, and is what I used previously on my old windows box (although that required a bunch of steps I'd rather forget).

## Configuring USB port on Linux

As I noted above, when I opened CHIRP and attempted to clone the memories from my FT-65r to my Linux PC, nothing happened. Even though Linux recognized the Serial cable, there still was a permissions issue.

Step 1: **Identify the Driver**

The first thing to accomplish is to determine the system identifier for USB-to-serial cable. 

```
lsusb
```
This command lists out all of the ports and associated drivers. Since the Prolific cable has an integrated chip, it is listed as `Bus 001 Device 004: ID 067b:2303`. For the ID specifically (_067b:2303_), the first half is the maker's ID (_067b_ is assigned to Prolific) and the second half is the product ID (_2303_ is the PL2303 chip). NOTE: If the cable did not have a chip (a plain cable/wires only), it would not appear as a device in the list.

![port and driver list](/images/blog/list-usb-port-devices-linux.png)

Step 2: **Verify the Assigned Port**

Now that we've identified the device, let's determine what USB port it is assigned to.

```
sudo dmesg | grep pl2303
```
For references, `dmesg` doesn't do initiate any system actions or modifications. It only reads a log. The Linux kernel keeps a running log in memory of what its hardware drivers do, and `dmesg` prints it. The registering and attaching already happened when I plugged the cable in or when the machine booted. Running `dmesg` just shows the record, so it's safe to run as often as you like and changes nothing. Therefore, this command confirms which `/dev/ttyUSB*` port Linux assigned to the cable. I see a line ending in `pl2303 converter now attached to ttyUSB0` (or `ttyUSB1`).

![dev/ttyUSB80](/images/blog/verify-port-linux-chirp.png)

The output confirmed that the `pl2303` cable was registered, detected and attached to `ttyUSB0`.


Step 3: **Grant Serial Port Permissions**

```
sudo usermod -a -G dialout $USER
```

By default, standard user accounts do not have permission to read or write to `/dev/ttyUSB0`. We have to add our user to the `dialout` group, which is a system group that grants non-root users read/write access to serial ports and USB-to-serial devices. Previously this was for dial-up modems of the past; today it is used for hardware, microcontrollers and terminal tools.

To confirm my user was added to the `dialout` group, I piped the output of `groups` to my terminal:

```
groups | grep -w dialout
```

Now that the Group change has been submitted, I had to reboot my Linux PC for changes to take effect.

## Cloning memories to local

After rebooting, I initiated the CHIRP app and plugged my SCU-35 cable into a USB port. In the *Radio* menu, I selected *Download from Radio*, and chose the `USB Serial Controller (ttyUSB0)` Port. Inserted the programming cable's 2.5mm plug into the radio jack, turned on the HT and clicked *OK* in CHIRP. The memories began to clone from the radio into CHIRP, and I was off to the races.

![chirp-clone](/images/blog/select-port-vendor-model-chirp.png)

Hope this helps you get started with your own use of CHIRP and USB Serial connections in Linux. Now that I'm set up with CHIRP, I should be ready to move forward with the next phase of my HF station setup (which is way more interesting): *Antenna and Feed Line* design. 

See you on the air,

73 de KD7MTN

-----

Back to [Essays and Notes](/blog)
