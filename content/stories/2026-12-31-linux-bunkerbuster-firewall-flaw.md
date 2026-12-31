+++
title = "BunkerBuster Flaw Lets Attackers Bypass IPv6 Firewall Rules"
date = 2026-12-31T03:00:00-05:00
lastmod = 2026-12-31T03:00:00-05:00
draft = false
slug = "linux-bunkerbuster-firewall-flaw"
summary = "A flaw tracked as CVE-2026-157642 lets attackers reach services blocked by IPv6 firewall rules by exploiting connection-tracking reassembly."
description = "The bug entered the mainline kernel in version 3.13 in January 2014, and no attacks using the flaw have been reported."
author = "Seven Lights"
categories = ["Technology"]
tags = ["linux","security","firewall","ipv6"]
image = "/images/stories/linux-bunkerbuster-firewall-flaw.webp"
image_alt = "A server room corridor with blinking racks and a technician checking a monitor, cool blue light, documentary realism, no readable text"
refs = 3
audio = false
+++
![A server room corridor with blinking racks and a technician checking a monitor, cool blue light, documentary realism, no readable text](/images/stories/linux-bunkerbuster-firewall-flaw.webp)

A flaw in the Linux kernel, called BunkerBuster and tracked as CVE-2026-157642, lets attackers reach services blocked by IPv6 firewall rules.

The flaw needs its own fix, separate from an earlier IPv6 firewall bypass patched this month. Administrators who installed this month's kernel updates for the earlier flaw, CVE-2026-139281, are not covered against the new one. Each flaw has its own patch, and installing one does not fix the other.

The bug entered the mainline kernel in version 3.13 in January 2014. When a large IPv6 message arrives split into fragments, the kernel's connection-tracking code puts the pieces back together before firewall checks run. BunkerBuster makes the kernel record the wrong position for the part of the packet that names the destination port when other optional IPv6 headers come before the fragment data.

A demonstration stopped at the SSH password prompt, and no attacks using the flaw have been reported. The bypass needs IPv6 fragments from the internet to reach an unpatched server and go through connection-tracking reassembly.

The kernel team named fixed releases when it disclosed the issue last week. No fixed release is listed for the older series, though distributions can backport the fix. The kernel team recommends updating to the latest stable kernel release rather than applying individual patches, because individual changes are never tested in isolation.

As of today, Ubuntu, Debian, Red Hat Enterprise Linux and Amazon Linux have not shipped fixed kernels for their stable releases. Red Hat marks RHEL 8, 9 and 10 kernels as affected, with no update yet, and rates the flaw Important with a preliminary CVSS score of 7.6.

The flaw is not in CISA's Known Exploited Vulnerabilities catalog. Until a distribution update arrives, the only temporary measure in the advisories reviewed is Red Hat's mitigation guidance to disable IPv6 where it is not needed, with the warning that this breaks applications that depend on it.

## Sources
- [The Hacker News](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/new-bunkerbuster-linux-kernel-flaw-lets-attackers-bypass-firewalls/)
- [TechRadar](https://www.techradar.com/pro/security/12-year-old-bunkerbuster-linux-kernel-security-flaw-could-let-attackers-get-past-firewalls)
