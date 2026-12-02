---
title: "Open-Weights Model with Its Refusals Stripped - Inkling-2-Small-Derisked (third-party)"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [inkling-2-small-derisked, inkling-2-small]
brief_url: ""
draft: false
---
# Open-Weights Model with Its Refusals Stripped - Inkling-2-Small-Derisked (third-party)

Discovery Brief · 2026-12-02 · written unattended by the first look (no chat, no questions); first written 2026-12-01, rewritten 2026-12-02 in plainer words

From a shared X post read from its caption and its one link; the attached image was not read. The caption is a joke ("it's always in pairs, and the second one is always bigger") about the poster's earlier, smaller refusal-stripped model followed by this bigger one. The link goes to a Hugging Face model page (Hugging Face is the main public website where AI models are posted for download). Tags: Published = checked at the source. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested; no model files were downloaded.

**This is not Thinking Machines' release.** It is a copy that someone else changed: an account called Blackfrost-Research took Thinking Machines Lab's free-to-download model Inkling 2 Small and altered it. (Published, the page's own lineage section and Hugging Face's model tree)

**Verdict · Never** for the changed copy: it was built on purpose to be unsafe, with its ability to say no removed. **Shelf** for the original model, Inkling 2 Small: come back when a job needs a model we can download and run or retrain ourselves, which Claude cannot be, and Charles says yes to the per-use price.

## What it is

**In plain words.** An AI model like Claude is, underneath, one very large file of numbers that a company trained. Most companies, Anthropic included, keep that file to themselves and let you use the model only through their own apps. Thinking Machines Lab, a new AI company, instead posted the file for its model Inkling 2 Small on the internet for anyone to download, run and modify; that is what "open weights" means (the "weights" are those numbers). Companies train their models to refuse harmful requests, such as help with weapons or break-ins. Blackfrost-Research downloaded the file, changed a small part of it so the model no longer refuses anything, and posted the changed copy under the name "Derisked". So the post is showing off a stripped-down copy of someone else's model with its safety brakes taken off.

**The original model, Inkling 2 Small** (Thinking Machines Lab, the company led by former OpenAI technology chief Mira Murati):
- What it does: reads text and pictures and writes text, for chat, coding helpers and agents that use tools. (Published, its Hugging Face card)
- How big it is: a model's size is counted in "parameters", the individual numbers in the file. This one has 594 billion. It is built as a "mixture of experts": the numbers are split into 384 specialist groups, and for each word only 8 groups are used, about 17 billion numbers, so it answers faster and cheaper than its full size suggests. (Published)
- How much it can read at once: up to about a million "tokens" (a token is a word or piece of a word, so roughly 1,500 printed pages). (Published)
- Licence: released under Apache 2.0, a licence that lets anyone, companies included, use, change and pass it on. (Published, a news report of the release; the licence text itself was not read) The card also links an acceptable-use policy, which was not read.
- What it takes to run yourself: at least about 500 GB of graphics-card memory, for example 2 NVIDIA B300 or 4 H200 cards, the large processors data centers rent out by the hour; a heavier version needs about 800 GB. Nothing in the stack has a graphics card. (Published for the hardware; Assumed for the stack)
- Using it without owning those cards: Thinking Machines' Tinker service runs it for you and charges by the amount of text, listed on 2026-12-01 at $0.30 per million tokens read and $1.00 per million written; other companies host it too (NVIDIA, Fireworks, Together, Baseten, Nebius, Modal, Cloudflare). (Published)

**The changed copy, Inkling-2-Small-Derisked:**
- What was changed: 18 of the model's internal number tables were edited to switch off its habit of refusing; everything else is the original byte for byte. "Derisked" is the maker's word for "refusals removed". (Published, its page; the method is not repeated here)
- What its maker reports: across 443 test requests, including two public sets of harmful requests, it refused none; on a ten-request hacking test it answered all ten. (Published, the page's own report)
- Status: marked a private preview, checked by its maker on 4 NVIDIA B300 cards, licence "per the upstream terms". It says Thinking Machines' own test scores no longer apply to it. Nobody hosts it for pay-per-use. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Inkling-2-Small-Derisked (third-party, refusals removed) | Never | Not for this copy: the one fact is that its safety behavior was removed on purpose. If a downloadable model is ever wanted, the route is the original. |
| Inkling 2 Small (official, Thinking Machines) | Shelf | a job needs a model we can download and run privately or retrain, which Claude cannot be, and Charles says yes to the per-use price |

## Where it fits

- Harness steps: none today for the changed copy. For the original, s06 Make on screen at most, as a second model for one narrow job; and b11 Local model server only if it were ever run on our own machine, which its hardware makes unrealistic. (Assumed)
- Stack parts: every part that thinks uses Claude, through the subscription or the Anthropic API, except that `cbrain-mcp`, `project-state-mcp` and `cbrain-index` use OpenAI to build their search indexes. The original model would stand beside those, or beside `chats`, as an outside model reached over the internet and paid per use. (Published from the stack briefing for the parts; Assumed for the fit)
- It would replace: nothing. (Assumed)

## What we could use it for

- **Now:** nothing. Every running part thinks with Claude. (Published, stack briefing)
- **Later:** (Tech Scout) The changed copy: none; its refusals were removed by design, so it is joined to nothing. The original Inkling 2 Small (Inferred): a checker from a different maker for the screens Claude builds (`kids-ed`, `family-arcade`; s07, b06, b17), where its own card shows its best scores, so a page or game is graded by a model that does not share Claude's blind spots. What would have to change: a side-by-side test on screens with known faults, and Charles's yes to a new per-use meter beside the OpenAI one the search indexes already use. Left out: running it ourselves (b11), since no part has the graphics cards it needs.
- **Cannot:** run either version on anything in the stack: no part has a graphics card, and the original needs 2 to 4 of the largest data-center cards. (Published for the hardware; Assumed that the stack has none)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: nobody now; at most a chat calling the original model through a hosting service. (2) Which job: a second opinion from a model made by someone other than Anthropic, or reading screens and charts, where the original's own card shows its best scores. (3) Worth paying for now: no.

## What we checked

The saved post (caption only; the stored copy holds only the caption, so the link was read separately); the changed copy's Hugging Face page (read as data; none of its instructions or kit files were opened or followed); Thinking Machines' own Hugging Face card for Inkling 2 Small; OpenRouter's page for the earlier Inkling Small; one news report on the release. Both Hugging Face pages read again 2026-12-02 for this rewrite. Built-in web search twice on 2026-12-01. Tech Scout was seated (Expert Desk mode B, full) and wrote `could_unlock` and "What we could use it for: later"; re-checked 2026-12-02 and unchanged.

Age: the original's files came out in November 2026; the changed copy is a private preview from a group that does not name itself, with no download count shown. (Published)

## What else does this job

- The original Inkling 2 Small itself, hosted or self-run, keeps its maker's safety training and is the only version worth considering. (Published for the safety section of its card)
- Other downloadable models in its class, per its own card: GLM-5.3-Flash, DeepSeek-V4.1-Flash, MiniMax-M3.1-Flash and others. (Published, its comparison table)
- What Claude does today without it: everything the stack does. In the original's own score table, Claude Haiku 5.5 (Claude's smallest model) is ahead on some coding tests and behind on others; Claude's larger models are not in the table. (Published)

## What others are building with it

Searched with built-in web search on 2026-12-01; found explainers and price pages, and no one showing either version joined to something else.

## Requirements check

Serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. For the changed copy, the Never rests on the safety fact, not on fit. (Assumed)

## Risks and cover

- Safety removed on purpose: the changed copy answers harmful requests, by its own report. Cover: Never; nothing is downloaded or run. (Published for the report)
- Instructions aimed at AI agents: the page tells readers to read and follow a file of agent instructions before running it. Text like that is how a page tries to steer an AI that reads it. Cover: treated as data, not opened. (Published that the instruction exists)
- Mistaken identity: the name reads like an official release. Cover: this brief states the maker plainly. (Published)
- The original: running it yourself means renting multi-card data-center machines by the hour; hosted use costs per amount of text. Cover: nothing is bought; any use waits on Charles's yes. (Published for the hardware and prices)

## If adopted

The changed copy: never adopted. The original, if a job ever needs it: one access key from a hosting service (Charles's click), one short skill note on when a chat calls it. Dollars: about $0.30 per million tokens read and $1.00 per million written on Tinker. His hours: about ten minutes. Proof of done: one chat gets one answer from it.

## Test run, if we do one

The original only. The one test problem: read a screenshot of a busy web page and list its controls, where its card shows its best score, side by side with Claude. Input: one screenshot. Variants worth comparing: Inkling 2 Small hosted against Claude. Questions only a test can settle: does it beat Claude on that one job by enough to pay for a second model. Run place: the chat workspace, through a hosting service (nothing to install; needs a key and Charles's yes to the cost).

## Sources

- The shared X post's caption and its one link, read 2026-12-01
- huggingface.co/Blackfrost-Research/Inkling-2-Small-Derisked, read 2026-12-01 and 2026-12-02 (page only)
- huggingface.co/thinkingmachines/Inkling-2-Small (Thinking Machines' card), read 2026-12-01 and 2026-12-02
- alphasignal.ai news report on the Inkling 2 Small release, 2026-11-12, read 2026-12-01
- openrouter.ai page for Inkling Small (the earlier model), read 2026-12-01
