+++
title = "Backdoor Found in Anacron Packages Shipped With Debian and Ubuntu"
date = 2026-12-27T12:00:00-05:00
lastmod = 2026-12-27T12:00:00-05:00
draft = false
slug = "debian-anacron-backdoor"
summary = "Google security researcher Charlie Schaezlein disclosed a backdoor inserted into Debian's anacron package in December 2025 that lets an attacker run a selected 4 KB payload with root privileges."
description = "The implant affects anacron versions 2.3-46 through 2.3-53; an updated package exists for Ubuntu, but Debian has issued no security advisory yet."
author = "Seven Lights"
categories = ["Technology"]
tags = ["debian", "ubuntu", "anacron", "backdoor", "linux-security"]
image = "/images/stories/debian-anacron-backdoor.webp"
image_alt = "A dim server closet with an open rackmount server, bundles of network cables and a single amber status light glowing in the dark, cool blue shadows, wide landscape composition, documentary realism, no readable text"
refs = 3
audio = false
+++

![A dim server closet with an open rackmount server, bundles of network cables and a single amber status light glowing in the dark, cool blue shadows, wide landscape composition, documentary realism, no readable text](/images/stories/debian-anacron-backdoor.webp)

A backdoor inserted into Debian's anacron package in December 2025 has been disclosed by Google security researcher Charlie Schaezlein, who found the modification during an audit of Debian packages. The implant affects versions 2.3-46 through 2.3-53 and allows an attacker to run a small, preselected payload with root privileges.

Anacron is a Linux time-based job scheduler that ensures recurring tasks are executed even if the system is powered off at the scheduled time. The compromised packages ship with Debian and Ubuntu, and the affected code reaches other distributions as well.

The backdoor permits an attacker who already has limited access to a system to run a 4 KB payload matching a specific sha256 hash as root. The specific payload is unknown. Schaezlein said it is presumably a stager that runs additional code. The modification was added in a commit dated Dec. 16, 2025, , which LWN reported was added as a bug fix. Schaezlein reported the finding on the oss-security mailing list; his announcement includes details of the backdoor and a Python script to check whether anacron is vulnerable.

The disclosure matters because the flaw converts a modest initial foothold into full control of a machine. Scheduled-task software runs with elevated privileges by design, which makes a planted implant in such a package a direct path from limited access to root.

An updated package is available for Ubuntu. As of the disclosure there was no Debian Security Advisory and no updated package for Debian. BleepingComputer reported that the affected code also reaches Kali Linux. The audit was conducted during a review of Debian packages, and the implant had sat unnoticed for nearly a year before Schaezlein's checks surfaced it.

System administrators can use the published check script to determine whether their anacron versions fall within the affected range while they wait for a Debian fix.

## Sources

- [LWN](https://lwn.net/Articles/1116500/)
- [The Hacker News](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)
