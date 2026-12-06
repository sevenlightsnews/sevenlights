+++
title = "OpenAI and Anthropic Confirm Weaknesses in Internet Cryptography"
date = 2026-12-06T03:20:00-05:00
lastmod = 2026-12-06T03:20:00-05:00
draft = false
slug = "openai-anthropic-cryptography-weaknesses"
summary = "OpenAI and Anthropic said researchers at both companies independently discovered weaknesses in some of the cryptography that protects the internet while testing unreleased AI models."
description = "The companies reported the findings to the U.S. government and said the underlying mathematics have always contained the weaknesses, which pose no immediate threat to the public."
author = "Seven Lights"
categories = ['Technology']
image = "/images/stories/openai-anthropic-cryptography-weaknesses.webp"
tags = ['cryptography', 'openai', 'anthropic', 'post-quantum']
image_alt = "A dark data center aisle lined with server racks glowing blue and amber, a large geometric lattice of interconnected nodes floating above the aisle like a luminous security seal, fine fracture lines spreading through part of the pattern, shallow depth of field, cool tones, no people, no readable text, 3:2"
refs = 4
+++

![A dark data center aisle lined with server racks glowing blue and amber, a large geometric lattice of interconnected nodes floating above the aisle like a luminous security seal, fine fracture lines spreading through part of the pattern, shallow depth of field, cool tones, no people, no readable text, 3:2](/images/stories/openai-anthropic-cryptography-weaknesses.webp)

OpenAI and Anthropic confirmed that researchers at the two companies independently discovered weaknesses in some of the cryptography that protects the internet while testing unreleased AI models. The weaknesses had always existed in the underlying mathematics, rather than being introduced by a software update, the companies said. The findings do not pose an immediate threat to the public and do not affect United States post-quantum cryptography standards.

The companies reported their findings to the United States government and consulted officials on what to disclose and when. A December 2 joint statement from U.S. cybersecurity agencies acknowledged discoveries affecting some cryptography in use but said recent AI advances did not present an immediate and widespread threat.

The National Security Agency's December 2 advisory urged operators of national security systems to accelerate the transition to post-quantum cryptography. The agency warned that adversaries already collect encrypted information in the hope of decrypting it later. It singled out firmware signatures, which devices use to verify updates, and hardware trust mechanisms, because replacing their cryptography can require replacing the equipment itself.

The companies have not publicly disclosed which algorithms are affected or explained how their models revealed the weaknesses. A weakness in the mathematics differs from a coding error in a single product. Updating one application can fix an implementation error, but a weakness in the design may affect multiple products that rely on the same method. Without more details, website operators cannot tell from the announcement whether their HTTPS certificates, virtual private networks, or software-signing systems use the affected cryptography. The disclosure does not say that anyone has decrypted internet traffic.

In their joint disclosure, OpenAI and Anthropic said they had restricted access to the findings and tightened security around their most capable models. They are also adding safeguards to commercial and internal models to limit their use in developing attacks on widely used cryptography. Both companies said they would move their own systems to post-quantum cryptography.

The shift is already reaching web infrastructure. Let's Encrypt is accelerating work on post-quantum HTTPS certificates, with early February 2027 as a target rather than a confirmed launch date. The rollout depends partly on browser support, so changing how websites prove their identity requires coordination across providers.

Security teams need not wait for the affected algorithms to be named. They can inventory where public-key cryptography is used, ask vendors which products support the federal standards, and identify equipment that cannot be upgraded. Prioritizing systems that protect data that must remain confidential for years gives a concrete starting point, the reporting noted, without assuming that today's encrypted connections have been compromised.

## Sources

- [Cyber Security News](https://cybersecuritynews.com/openai-and-anthropic-cryptography-weaknesses/)
- [The Verge](https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography)
- [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/)
- [Gizmodo](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464)
