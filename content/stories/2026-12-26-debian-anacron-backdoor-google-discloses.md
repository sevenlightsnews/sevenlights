+++
title = "Google Discloses Year-Old Backdoor in Debian's Anacron Utility"
date = 2026-12-26T03:00:00-05:00
lastmod = 2026-12-26T03:00:00-05:00
draft = false
slug = "debian-anacron-backdoor-google-discloses"
summary = "Google Security has disclosed a backdoor, present for about a year, in Anacron — the Linux utility that runs scheduled tasks missed while a computer is switched off — which executed hidden payloads with root privileges on Debian and its derivatives."
description = "Debian removed the backdoor in version 2.3-53.1; the malicious code change was submitted by the same person who filed the package issue it purported to fix, and the discovery recalls the XZ Utils incident."
author = "Seven Lights"
categories = ["Technology"]
tags = ["linux", "debian", "cybersecurity", "open-source", "supply-chain"]
image = "/images/stories/debian-anacron-backdoor-google-discloses.webp"
image_alt = "A dim server room with long rows of racks, one rack showing a single amber warning light among green indicators, cabling beneath a raised floor, cold blue lighting, no people, no readable text"
refs = 4
+++

![A dim server room with long rows of racks, one rack showing a single amber warning light among green indicators, cabling beneath a raised floor, cold blue lighting, no people, no readable text](/images/stories/debian-anacron-backdoor-google-discloses.webp)

Google Security has uncovered a backdoor in Anacron, a Linux utility that runs scheduled tasks missed while a computer was switched off, that had gone undetected in Debian for about a year and executed hidden payloads with root privileges. Reports said the affected software extends to derivatives of Debian, including Ubuntu and Kali Linux.

Charlie Schaezlein, writing on behalf of Google Security, said researchers found the backdoor during an audit of Debian packages. Google notified Debian's security team on December 23 and disclosed the finding publicly the next day on the oss-security mailing list. Debian removed the backdoor in version 2.3-53.1 and released the corrected package to its unstable branch.

The malicious change appeared to add a way for Anacron to verify files using hashes, digital fingerprints of file content. The same person who submitted the change had filed the Debian issue it was meant to address.

A description of the flaw on CVE.org says the reverted code change contained a local code-execution backdoor. It is exploitable by a user able to create content in the temporary directory that matches a specific SHA-256 hash, and the backdoored software executed by default as root in a current production non-LTS Linux desktop distribution. The same description notes a mitigating factor: exploitation generally requires local access, and content matching the specific hash may realistically be known only to the backdoor's author.

The discovery has echoes of the XZ Utils backdoor incident, in which malicious code was introduced into a widely used compression library through a package maintenance pipeline. Canonical said Anacron contained a hidden backdoor in code that verified job script hashes.

The corrected package is available through Debian's unstable branch, and examination of the incident continues on the oss-security mailing list, where maintainers and researchers are comparing notes on how a change submitted by an interested party passed review.

## Sources

- [LWN](https://lwn.net/Articles/1116500/)
- [Cyber Security News](https://cybersecuritynews.com/debian-anacron-backdoor/)
- [The Hacker News](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/)