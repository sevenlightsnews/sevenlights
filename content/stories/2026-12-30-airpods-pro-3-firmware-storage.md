+++
title = "AirPods Pro 3 Firmware Glitch Is Filling Up iPhones' Storage"
date = 2026-12-30T03:00:00-05:00
lastmod = 2026-12-30T03:00:00-05:00
draft = false
slug = "airpods-pro-3-firmware-storage"
summary = "A faulty firmware release for the AirPods Pro 3 is filling up iPhones' storage with repeated update downloads that never install, according to users and an Apple developer forum post."
description = "The update appears as version 91.x instead of the expected 9.1.47.0, so it fails its version check and never installs, but iOS keeps downloading it; each unpacked copy is about 18MB."
author = "Seven Lights"
categories = ["Technology"]
tags = ["apple", "airpods", "ios", "firmware", "iphone-storage"]
image = "/images/stories/airpods-pro-3-firmware-storage.webp"
image_alt = "A pair of white wireless earbuds beside a smartphone on a workbench, the phone screen showing an abstract storage meter of colored blocks, clean product lighting from the side, wide landscape composition, documentary realism, no readable text"
refs = 4
audio = false
+++

![A pair of white wireless earbuds beside a smartphone on a workbench, the phone screen showing an abstract storage meter of colored blocks, clean product lighting from the side, wide landscape composition, documentary realism, no readable text](/images/stories/airpods-pro-3-firmware-storage.webp)

A faulty firmware release for the AirPods Pro 3 is filling up iPhones' storage with repeated update downloads that never install, according to users and reports compiled by technology outlets.

The update appears in Apple's firmware catalog as version 91.x instead of 9.1.47.0, so it fails its check and never installs, but iOS keeps downloading it, according to AppleInsider. Users report the leftover copies taking up hundreds of megabytes to gigabytes.

When an affected iPhone checks for an update, the catalog tells it that new firmware is available. The phone downloads and unpacks it, but the file turns out to contain the already-installed 9B47 firmware, so the AirPods reject it. The next time the phone checks, the cycle starts again. Apple first released the 9B47 firmware for AirPods Pro last month. Each unpacked copy is about 18MB.

iOS does remove the files over time, but one developer says cleanup pauses while the AirPods are connected and often fails when it runs. The copies therefore accumulate faster than they are deleted, taking up the iPhone's System Data.

The version number itself is malformed. The second half of the version is set to around 3.4 quadrillion (3,431,000,029,700,000), which gets shortened to the 32-bit value 4,059,996,064 on iOS, according to 9to5Mac, which cited Gizmodo.

Apple user Steven Chang may have been the first to formally identify the issue, posting his observations to the company's developer forums last week, as shared by Gizmodo. One developer posted that the problem returned even after a clean restore: after erasing the iPhone and restoring it to the latest public release, iOS 27.3.1 (24C101), without restoring a backup, "23 minutes after the restore finished, the phone downloaded the A3064 catalog, and three seconds later uarpd logged the first 'Asset DENIED due to firmware version.'" Within 45 minutes, iOS generated a uarpd disk-writes report of 1,073 MB in 2,659 seconds.

## Sources

- [AppleInsider](https://appleinsider.com/articles/26/12/29/airpods-pro-3-firmware-issue-is-filling-up-your-iphones-storage?utm_source=rss)
- [9to5Mac](https://9to5mac.com/2026/12/29/airpods-pro-3-storage-bug-iphone/)
- [Android Authority](https://www.androidauthority.com/airpods-update-bug-3750787/)
- [TechRadar](https://www.techradar.com/audio/earbuds-airpods/airpods-pro-3-using-up-loads-of-your-phone-storage-youre-not-alone-users-are-reporting-a-nasty-update-bug)