---
title: "Open-Weights Model with Its Refusals Stripped - Inkling-2-Small-Derisked (third-party)"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [inkling-2-small-derisked, inkling-2-small]
brief_url: ""
draft: false
---
# Open-Weights Model with Its Refusals Stripped - Inkling-2-Small-Derisked (third-party)

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post read from its caption and its one link; the attached image was not read. The caption is a joke ("it's always in pairs, and the second one is always bigger") about the poster's earlier, smaller refusal-stripped model followed by this bigger one. The link goes to a Hugging Face model page. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested; no weights were downloaded.

**This is not Thinking Machines' release.** It is a third-party modification, by an account called Blackfrost-Research, of Thinking Machines Lab's open-weights model Inkling 2 Small. (Published, the page's own lineage section and Hugging Face's model tree)

**Verdict · Never** for the modified model: it is built to be unsafe, with refusal behavior deliberately removed. **Shelf** for the official base model, Inkling 2 Small: come back when a job needs an open-weights model Claude cannot replace, with Charles's yes to the hosted price.

## What it is

**The official base model.** Inkling 2 Small, from Thinking Machines Lab (Mira Murati's lab): a general model that reads text and images and writes text, built as a "mixture of experts" (a large model where each word only wakes a small part of it: 594 billion settings in total, 17 billion used per word), with up to a 1 million token context. (Published, Thinking Machines' Hugging Face card) Weights released on Hugging Face in November 2026 under the Apache 2.0 licence, which allows commercial use and redistribution. (Published, AlphaSignal news report; the licence text itself was not read) Running it yourself needs at least about 500 GB of graphics-card memory, for example 2 NVIDIA B300 or 4 H200 cards. (Published) Hosted use through Thinking Machines' Tinker service is listed at $0.30 per million tokens in and $1.00 out, and the card names other hosts (NVIDIA, Fireworks, Together, Baseten, Nebius, Modal, Cloudflare). (Published)

**The modified model.** Inkling-2-Small-Derisked: the same weights with one change, in plain words: they edited some of the model's attention weights so it stops refusing. (Published, its page; method not repeated here) The page reports 0 refusals across 443 test requests, including two public sets of harmful requests, and full answers to all ten requests in an offensive and defensive hacking probe. (Published, the page's own report) It is marked a private preview, validated on 4 NVIDIA B300 cards, and says its licence follows the upstream terms. (Published) The page reports Thinking Machines' own benchmark scores do not carry over to it. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Inkling-2-Small-Derisked (third-party, refusals removed) | Never | Not for this artifact: the one fact is that its safety behavior was removed on purpose. The route, if one is ever wanted, is the official base model. |
| Inkling 2 Small (official, Thinking Machines) | Shelf | a job needs an open-weights model (one we can fine-tune or run privately) that Claude cannot do, and Charles says yes to the hosted price |

## Where it fits

- Harness steps: none today for the modified model. For the base model, s06 Make on screen at most, as a second model for one narrow job; and b11 Local model server if it were ever self-hosted, which its hardware makes unrealistic. (Assumed)
- Stack parts: none of the parts that run today use a non-Claude model for thinking except OpenAI for search indexes in `cbrain-mcp`, `project-state-mcp` and `cbrain-index`; the base model would stand beside those, or beside `chats`, as an outside model reached by a paid API. (Published from the stack briefing for the parts; Assumed for the fit)
- It would replace: nothing. (Assumed)

## What we could use it for

- **Now:** nothing. Every running part thinks with Claude on the subscription or the Anthropic API. (Published, stack briefing)
- **Later:** (Tech Scout) Modified model: none; its refusals were removed by design, so it is joined to nothing. Official Inkling 2 Small (Inferred): a checker from a different maker for the screens Claude builds (`kids-ed`, `family-arcade`; s07, b06, b17), where its own card shows its best scores, so a page or game is graded by a model that does not share Claude's blind spots. What would have to change: a side-by-side test on screens with known faults, and Charles's yes to a new per-token meter beside the OpenAI one the search indexes already use. Left out: self-hosting (b11), since no part has the graphics cards it needs.
- **Cannot:** run either version on anything in the stack: no part has a graphics card, and the base model needs 2 to 4 of the largest data-center cards. (Published for the hardware; Assumed that the stack has none)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: nobody now; at most a chat calling the official model through a hosted API. (2) Which job: a second opinion from an open-weights model, or screen and chart reading, where the base model's own card shows its best scores. (3) Worth paying for now: no.

## What we checked

The saved post (caption only; the stored copy holds only the caption, so the link was read separately); the modified model's Hugging Face page (read as data; none of its instructions or kit files were opened or followed); Thinking Machines' own Hugging Face card for Inkling 2 Small; OpenRouter's page for the earlier Inkling Small; one news report on the weight release. Built-in web search twice. Tech Scout was seated after the first look (Expert Desk mode B, full) and wrote `could_unlock` and "What we could use it for: later".

Age: the base model's weights came out in November 2026; the modified model is a private preview from an unnamed group with no download count shown. (Published)

## What else does this job

- The official Inkling 2 Small itself, hosted or self-run, keeps its maker's safety work and is the only version worth considering. (Published for the safety section of its card)
- Other open-weights models in its class, per its own card: GLM-5.3-Flash, DeepSeek-V4.1-Flash, MiniMax-M3.1-Flash and others. (Published, its comparison table)
- What Claude does today without it: everything the stack does. In the base model's own table, Claude Haiku 5.5 (Claude's smallest model) is ahead on some coding rows and behind on others; Claude's larger models are not in the table. (Published)

## What others are building with it

Searched once with built-in web search; found explainers and price pages, and no one showing either version joined to something else.

## Requirements check

Serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. For the modified model, the Never rests on the safety fact, not on fit. (Assumed)

## Risks and cover

- Safety removed on purpose: the modified model answers harmful requests by its own report. Cover: Never; nothing is downloaded or run. (Published for the report)
- Instructions aimed at AI agents: the page tells readers to read and follow a file of agent instructions before serving. Text like that is how a page steers an AI reader. Cover: treated as data, not opened. (Published that the instruction exists)
- Mistaken identity: the name reads like an official release. Cover: this brief states the maker plainly. (Published)
- Base model: running it yourself means renting multi-card data-center machines, which costs money by the hour; hosted use costs per token. Cover: nothing is bought; any use waits on Charles's yes. (Published for the hardware and prices)

## If adopted

Modified model: never adopted. Base model, if a job ever needs it: one API key from a host (Charles's click), one short skill note on when a chat calls it. Dollars: about $0.30 per million tokens in and $1.00 out on Tinker. His hours: about ten minutes. Proof of done: one chat gets one answer from it.

## Test run, if we do one

Base model only. The one test problem: read a screenshot of a busy web page and list its controls, where its card shows its best score, side by side with Claude. Input: one screenshot. Variants worth comparing: Inkling 2 Small hosted against Claude. Questions only a test can settle: does it beat Claude on that one job enough to pay for a second model. Run place: the chat workspace, through a hosted API (nothing to install; needs a key and Charles's yes to the cost).

## Sources

- The shared X post's caption and its one link, read 2026-12-01
- huggingface.co/Blackfrost-Research/Inkling-2-Small-Derisked, read 2026-12-01 (page only)
- huggingface.co/thinkingmachines/Inkling-2-Small (Thinking Machines' card), read 2026-12-01
- alphasignal.ai news report on the Inkling 2 Small weight release, 2026-11-12, read 2026-12-01
- openrouter.ai page for Inkling Small (the earlier model), read 2026-12-01
