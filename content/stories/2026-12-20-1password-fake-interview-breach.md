+++
title = "Fake Job Interview Led to 1Password Breach, Company Says"
date = 2026-12-20T03:00:00-05:00
lastmod = 2026-12-20T03:00:00-05:00
draft = false
slug = "1password-fake-interview-breach"
summary = "Attackers who stole customer data from 1Password in November first infected a developer's personal computer with malware during a fake job interview, the company said in a technical report."
description = "The intruder used a stolen GitHub token to push malicious code that reached production; 1Password said it will retire its corporate Linux devices."
author = "Seven Lights"
categories = ["Technology"]
tags = ["1password", "data breach", "github", "cybersecurity", "social engineering"]
image = "/images/stories/1password-fake-interview-breach.webp"
image_alt = "A dim home office at night, an open laptop casting cold light on a desk, a video-call window glowing on the screen reflected in the dark window, a coffee cup and notepad beside the keyboard, isolated mood, documentary realism, no faces, no readable text"
refs = 3
audio = false
+++

![A dim home office at night, an open laptop casting cold light on a desk, a video-call window glowing on the screen reflected in the dark window, a coffee cup and notepad beside the keyboard, isolated mood, documentary realism, no faces, no readable text](/images/stories/1password-fake-interview-breach.webp)

A fake job interview led to the compromise of customer data at 1Password in November, the password management and identity protection company has revealed in a technical report. The incident occurred between November 17 and November 19, when a threat actor downloaded 1Password source code and customer data and pushed malicious code to a backend service.

It began in early November, when the threat actor approached a 1Password developer with a fake job offer from a large European fintech organization, the company said. The developer agreed to a live coding challenge and on November 14 downloaded a repository on a personal device to complete the exercise. The download contained malicious code. That allowed the threat actor to use an established SSH connection to pivot to the developer's 1Password Linux device and steal a GitHub CLI OAuth token for the company's internal GitHub environment.

On November 17 the attacker used the stolen token to access 1Password's GitHub organization, verify permissions and download certain repositories. On November 19 the threat actor returned, cloned more repositories and pushed malicious code, tagging it as a release and triggering release automation that deployed the backend service to production. The hackers also used an AWS service account access key hard-coded in one of the stolen repositories to list file names on a non-production bucket. They built a list of repositories to target, then deployed their own workflow to exfiltrate secrets in encoded form so they would not be flagged by GitHub, and used the stolen secrets to expand their access.

The report identified holes in endpoint security and software release controls. 1Password said it will ditch its corporate Linux devices, according to The Register.

The episode is an example of social engineering reaching production systems through a personal machine: the interview supplied the malware, the developer's device supplied the credentials, and a routine release supplied the path into production. The company has not said which customer data categories were exposed beyond the source code and data downloaded during the November window.

## Sources

- [SecurityWeek](https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/)
- [The Register](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662)