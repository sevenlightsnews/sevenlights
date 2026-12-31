+++
title = "Red Hat Takes Ansible Galaxy Offline After Security Breach"
date = 2026-12-31T03:00:00-05:00
lastmod = 2026-12-31T03:00:00-05:00
draft = false
slug = "red-hat-ansible-galaxy-hack"
summary = "Red Hat took Ansible Galaxy offline after a zero-day attack exposed API tokens, a database password and an AWS key pair, researchers said."
description = "Lava traced the intrusion to a December 7 attack on Galaxy's production systems and found 31 Galaxy API tokens and 62 GitHub user tokens in logs."
author = "Seven Lights"
categories = ["Technology"]
tags = ["red-hat","ansible","security","hack"]
image = "/images/stories/red-hat-ansible-galaxy-hack.webp"
image_alt = "A dark operations center with rows of monitors showing system dashboards, a technician on a headset, documentary realism, no readable text"
refs = 3
audio = false
+++
![A dark operations center with rows of monitors showing system dashboards, a technician on a headset, documentary realism, no readable text](/images/stories/red-hat-ansible-galaxy-hack.webp)

Red Hat took Ansible Galaxy offline after a security breach that exposed credentials, and the vendor is investigating.

The intrusion, involving exploitation of a zero-day vulnerability, was discovered by security firm Lava, which traced it to a December 7 attack on Galaxy's production systems. The company notified Red Hat on December 26.

The weakness was in how Galaxy handled newly uploaded collections, the packages used to share Ansible content. Code in an upload could run while its documentation was being gathered, and if that step failed, the output ended up in a public log.

Lava researchers counted 14 uploads in less than 20 minutes and found 31 Galaxy API tokens and 62 GitHub user tokens in the logs. They also identified the production database password and an AWS key pair. Lava said the attacker had obtained Galaxy administrator credentials.

It is not yet known whether any existing collection was modified. StepSecurity separately reviewed 1,026 collection versions published between December 7 and 26 and found no malicious changes in those that users would install. The company stressed it could only check what public mirrors had preserved, so tampering cannot fully be ruled out.

Both companies said Red Hat turned off the documentation step in a deployment configuration on December 27. Galaxy's credentials have been rotated and all user sessions terminated.

Lava and StepSecurity urged users to check every collection downloaded since December 7. Registries that organizations host themselves are also likely at risk, because Red Hat's Private Automation Hub and Galaxy NG rely on the same import component, Lava said. Red Hat said it turned off the documentation step in a deployment configuration, and both firms said the change linked to Red Hat's hosted Automation Hub, though it is unclear whether that service was exploited. Users who installed collections during the exposure window should review them before reuse.

## Sources
- [SecurityWeek](https://www.securityweek.com/red-hat-investigating-ansible-galaxy-hack/)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)
- [TechRadar](https://www.techradar.com/pro/security/red-hat-takes-ansible-galaxy-down-following-suspected-security-breach)
