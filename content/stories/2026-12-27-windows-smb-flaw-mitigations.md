+++
title = "Microsoft Urges Mitigations for Unpatched Windows SMB Flaw"
date = 2026-12-27T03:00:00-05:00
lastmod = 2026-12-27T03:00:00-05:00
draft = false
slug = "windows-smb-flaw-mitigations"
summary = "Microsoft warned of an unpatched flaw in Windows' Server Message Block protocol that could let an attacker who intercepts network traffic read, modify or delete shared files without valid credentials, and urged organizations to apply one of three mitigations while a patch is developed."
description = "The nonce-reuse weakness in SMB 3.1.1 affects Windows 11 versions 23H2 through 26H2 and Windows Server 2022 and 2025; Microsoft rates exploitation less likely."
author = "Seven Lights"
categories = ["Technology"]
tags = ["microsoft", "windows", "vulnerability", "security", "smb"]
image = "/images/stories/windows-smb-flaw-mitigations.webp"
image_alt = "A server room aisle with network cables and rows of indicator lights, cool blue lighting, shallow depth of field, wide landscape composition, documentary realism, no readable text"
refs = 3
audio = false
+++

![A server room aisle with network cables and rows of indicator lights, cool blue lighting, shallow depth of field, wide landscape composition, documentary realism, no readable text](/images/stories/windows-smb-flaw-mitigations.webp)

Microsoft has warned of an unpatched vulnerability in the Server Message Block protocol built into Windows. The flaw could allow an attacker who intercepts certain network traffic to read, modify or delete shared files without valid credentials, Microsoft said. The company has urged organizations to apply interim mitigations while a patch is developed.

The flaw, catalogued as CVE-2026-126983 and carrying a CVSS score of 7.4, is a nonce reuse weakness in SMB 3.1.1. The Samba open-source project, which lets Linux and Unix systems communicate with Windows, addressed the same weakness earlier this month. Microsoft said the bug affects multiple releases of Windows 11, versions 23H2 through 26H2, along with Windows Server 2022 and 2025.

In a security advisory published Wednesday, Microsoft wrote: "An attacker who can intercept SMB traffic for a session that negotiated AES-GMAC signing could forge signed SMB messages for that session. The attacker could then read, modify or delete files that the signed-in user can access." The company listed the bug as publicly disclosed with no known exploitation and rated the likelihood of exploitation less likely. The advisory acknowledged Dave Aitel of OpenAI and Stefan Metzmacher of the Samba Team.

A patch is in development. In the meantime, Microsoft recommended one of three mitigations, warning that each trades some performance or functionality for protection. The first is to enforce SMB encryption, the only supported option for systems using SMB over RDMA, though clients without SMB 3.0 or later would be unable to connect. The second is to remove AES-GMAC from the signing algorithm order; connections would then fall back to AES-CMAC, which Microsoft said is not vulnerable to nonce reuse because it is a PRF-based MAC. That option should not be used on systems running SMB over RDMA, where a pre-existing signing issue can cause a system bug check when a signing algorithm other than AES-GMAC is used. The third is to disable SMB Multichannel, which eliminates the session-binding path the flaw exploits but significantly reduces performance in multi-NIC and RDMA environments and disables SMB Direct.

Organizations were advised to choose the option that fits their environment, with particular care for systems using SMB over RDMA. No exploitation of the flaw has been reported.

## Sources

- [SecurityWeek](https://www.securityweek.com/in-other-news-rsa-quantum-research-polish-energy-firms-hacked-unpatched-windows-smb-flaw/)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw/)
- [The Register](https://www.theregister.com/security/2026/12/24/apply-mitigations-now-for-this-unpatched-windows-smb-bug/5318418)