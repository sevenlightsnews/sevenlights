+++
title = "Amazon Returns to the Model Race With Open-Weight 'Ergo'"
date = 2026-12-03T03:25:00-05:00
lastmod = 2026-12-03T03:25:00-05:00
draft = false
audio = false
slug = "amazon-open-weight-model-ergo"
summary = "Amazon unveiled Amazon Ergo, an open-weight reasoning model with 1.1 trillion parameters, at its re:Invent conference, the successor to the Nova family."
description = "Ergo ranks second among open-weight models on independent benchmarks, behind Moonshot AI's Kimi K3.1 Pro, and is priced well below leading closed models."
author = "Seven Lights"
categories = ["Technology"]
tags = ["amazon", "artificial intelligence", "open weights", "aws", "cloud computing"]
image = "/images/stories/amazon-open-weight-model-ergo.webp"
image_alt = "A modern server room aisle with rows of black rack servers, faint blue and green indicator lights, neatly bundled fiber optic cables, cool blue light fading into darkness, polished concrete floor, shallow depth of field, documentary realism, no readable text, no logos, no people, 3:2"
refs = 3
+++

![A modern server room aisle with rows of black rack servers, faint blue and green indicator lights, neatly bundled fiber optic cables, cool blue light fading into darkness, polished concrete floor, shallow depth of field, documentary realism, no readable text, no logos, no people, 3:2](/images/stories/amazon-open-weight-model-ergo.webp)

Amazon returned to releasing large artificial-intelligence models on Tuesday, unveiling Amazon Ergo, an open-weight reasoning model, at its re:Invent conference in Las Vegas. Ergo succeeds the Nova family, last updated a year ago, and is aimed at software development and enterprise agent work.

Ergo is a mixture-of-experts transformer with 1.1 trillion parameters, of which 55 billion are active for each token, the company said. It accepts a context of one million tokens and can produce outputs of up to 128,000 tokens. On Amazon's Bedrock service it runs at more than 400 output tokens a second, priced at $1 per million input tokens and $3 per million output tokens.

The weights may be downloaded free from Hugging Face and run on customers' own hardware. Under Amazon's license, model-as-a-service providers with combined annual revenue above $20 million must sign a separate written agreement to resell Ergo; other commercial uses are exempt. Licensees are barred from attempting to reconstruct the data used to train the model.

Amazon's benchmarks placed Ergo among the top two open-weight models, generally behind Kimi K3.1 Pro of Moonshot AI in China. Artificial Analysis scored Ergo 38 on its Intelligence Index against 47 for Kimi. Peter DeSantis, the executive leading Amazon's AI efforts, said Ergo completed benchmark tasks 50 percent faster and at 10 percent lower cost than Kimi, and 3.5 times faster and at one-tenth the cost of Anthropic's Opus 5.5, while still trailing the newest closed models.

DeSantis acknowledged at the keynote that it had been awkward fielding customer questions about Amazon's apparent retreat from model making. He said Ergo performs well because Amazon hides its evaluation questions during training rather than "teaching to the test." Ron Diamant, a vice-president for Amazon's Trainium chips, said Ergo beats the larger 2.8-trillion-parameter Kimi on many benchmarks because model and silicon were designed together. He said further Ergo versions are planned in the year ahead.

The release arrives as DeepSeek, Alibaba and Moonshot dominate the open-weight field and as the Commerce Department has weighed requiring businesses to license Chinese models. Diamant said Amazon is also selling provenance: the most capable open-weight model available from an American company with a reputation customers trust.

## Sources

- [Mashable](https://mashable.com/tech/amazon-announces-open-weight-ai-model-amazon-ergo)
- [WIRED](https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/)
- [The Register](https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855)
