---
title: "Short AI Video Clips from a Written Shot Plan - MAGI-2 with its Claude Prompt Skill"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [magi-2]
brief_url: ""
draft: false
---
# Short AI Video Clips from a Written Shot Plan - MAGI-2 with its Claude Prompt Skill

Discovery Brief · 2026-12-01 · written unattended (no chat, no questions)

From a shared X post by Matt Shumer about MAGI-2, Sand.ai's video model, and a Claude skill he published for writing MAGI-2 prompts. A video post read from its caption only: this brief never describes what the video shows. The caption links his skill (a GitHub gist) and gives his clip's cost as $2.70. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **Charles's yes to the cost** (about $15/month for the smallest Higgsfield plan, or about $2.70 a clip as the poster paid) **and a motion piece or an Explore clip wants generated footage**; then a test run. Nothing else in the tech stops Claude using it: Higgsfield has a connector Claude can drive.

## What it is

- **MAGI-2** is a text-and-picture-to-video model from Sand.ai. The full model makes clips of 4 to 30 seconds, 1080p only, wide (21:9) to tall (9:16), and takes up to 10 reference images, 5 videos and 5 audio files. It has no "avoid this" (negative) prompt. (Published: skill gist)
- **The skill** (one Markdown file in a gist, created 2026-11-25) teaches Claude to turn a plain request into a MAGI-2 shot plan: subject, camera, timing, references. It names extra reference files and a prompt-check script that the gist does not include, and says plainly that nothing was generated to test it. No licence stated. (Published: gist)
- **Where it runs:** through Higgsfield, a paid video service. Higgsfield's connector (mcp.higgsfield.ai) lets Claude submit jobs against plan credits; its tools expose no prompt-enhancer setting. Higgsfield's API has a separate balance billed per second. (Published: gist and Higgsfield blog)
- **Price:** Higgsfield plans are Starter $15/month for 200 credits, Plus $49 for 1,000 and Ultra $129 for 3,000 (blog, 2026-10-13). The poster paid $2.70 for his clip. (Published)
- **Open version:** a MAGI-2 Preview is on Hugging Face under Apache 2.0, 114B parameters (6B active), 10-second clips only, about 307 GB of weights and eight NVIDIA Hopper cards to run, released 2026-08-05. Out of reach for any machine here. (Published: model card)
- **Standing:** a Chinese tech outlet reports Sand.ai's own estimate of about 0.5 yuan per 10-second clip on 8×H100 and a #6 rank on Artificial Analysis's image-to-video board. (Published: DeepTech via Sina)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| MAGI-2 (via Higgsfield, with the prompt skill) | Shelf | Charles's yes to about $15/month (or about $2.70 a clip) and a motion piece or Explore clip wants generated footage; then a test run |

## Where it fits

- Harness steps: s06 Make on screen (clips for a page or a film). (Assumed)
- Stack parts: `chats` (Claude drives Higgsfield from a chat), `kids-ed` (short Explore clips), `b05` secrets vault and capped card (a paid account), `b16` one skill per tool pack (the prompt skill). (Assumed)
- Speed runs: arch-renders requirement 3, the menu of motion pieces, and its 20–30 second animated piece. (Assumed)
- It would replace: nothing running. Today motion pieces come from Blender or the browser. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing without the cost approved.
- **Later (Inferred, Tech Scout):** a 20–30 second trailer or intro clip for an arcade game, made from its character's turnaround picture as a reference image, with the prompt skill writing the shot plan before any paid try; and generated mood shots cut beside exact Blender Cycles flythroughs into one arch-renders motion piece with FilmCraft, sending only material meant to go outside. Either adds a second paid meter beside the arcade's Meshy credits. Its reusable idea, a skill that writes the model's own prompt format before a paid run, also fits the Meshy step today with no new spend.
- **Cannot:** exact, faithful footage of a real design: generated video drifts from the drawings (Assumed); run on any machine here (the open version needs eight data-centre cards; Published); anything for free.

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the shot plan with the skill and submits through the Higgsfield connector. (2) Which job: short mood or motion clips where exactness does not matter. (3) Worth a test now: only after Charles says yes to the cost.

## What we checked

Read today: the saved post, the linked skill gist, the Hugging Face model card for MAGI-2 Preview, a Chinese news write-up on Sand.ai's model, and Higgsfield's blog on models and plans. One built-in web search for outside work. Ground facts: Sand.ai is a funded video-model lab with an earlier open MAGI-1 release; Higgsfield is an established paid video service with a Claude connector. The skill itself is new and untested by its own author. Tech Scout was seated on this brief the same day and filled "Later" and `could_unlock`.

## What else does this job

- **Other models on the same Higgsfield plan:** Seedance 2.5, Kling 3.0 (about $0.084 a second), Veo 3.1, Runway Gen-4.5, Luma Ray3.2. (Published: Higgsfield blog)
- **A Blender Cycles fly-through on the PC:** exact to the model and free, but slower to make; shelf row `blender-cycles-pc`. (Assumed)
- **Browser-made motion** (three.js scenes recorded to video): what Claude does today. (Assumed)

## What others are building with it

None of the three builds found used MAGI-2 itself; all pair Claude with Higgsfield for other models.

1. **ai-film-pipeline** (GitHub, Gregory-Esman): Claude skills plus an orchestrator and quality checks driving Higgsfield and Seedance; its author reports a 30-second commercial for about $10 in credits. Date not shown. https://github.com/Gregory-Esman/ai-film-pipeline (Published)
2. **Claude + Higgsfield connector motion explainer** (a demo by Zubair Trabzada, written up by JQ AI Systems, 2026-07-28): Claude plans and submits shots for a short explainer. Shown working: a write-up only. (Published)
3. **claude-higgsfield** (GitHub, EthanMcDonnell): Claude skills plus a browser-driving connector that submit Seedance 2.0 prompts on Higgsfield's site. Date not shown. https://github.com/EthanMcDonnell/claude-higgsfield (Published)

## Requirements check

- **arch-renders:** conventions: no, generated buildings drift from the real design. Storyboard: the skill's shot plan helps. Motion menu: yes, as one mood option. Graphics quality: high per the model's ranking, untested here. Finish line's 20–30 second piece: within one 30-second clip. (Published for length and rank; Assumed for the rest)
- **kids-ed:** short clips for Explore pages: yes in concept, at a per-clip cost. (Assumed)

## Risks and cover

- **Money:** every clip costs credits. Cover: a capped plan on the capped card, only after Charles's yes. (Published for pricing; Assumed for the cover)
- **Drift from the real thing:** cover: use only for mood clips, never to show what a real design looks like. (Assumed)
- **Inputs leave for an outside service:** reference images and prompts go to Higgsfield and Sand.ai. Cover: check before sending any work material, and send none that is not meant to go outside. (Assumed)
- **The skill is untested and partly missing:** cover: check its advice against MAGI-2's own documentation in the test. (Published for the gaps)

## If adopted

What gets built: the prompt skill in Claude's skill pack and the Higgsfield connector in one chat, with a monthly cap. Dollars: about $15/month for the smallest plan. His hours: approving spend; judging the clips. Proof of done: one 20–30 second mood clip from a written shot plan, picked over a Blender or browser version for its job. (Assumed)

## Test run, if we do one

- The one test problem: one 20–30 second mood clip from a written shot plan.
- Input: a short brief and two or three reference images that may go outside.
- Variants worth comparing: MAGI-2 with the skill; MAGI-2 with a plain prompt; one other model on the same plan; a Blender or browser version.
- Questions only a test can settle: real credits per usable clip; how many tries a usable clip takes; whether the skill's shot plan beats a plain prompt.
- Run place: a chat with the Higgsfield connector, only after Charles's yes to the cost.

## Sources

- The shared X post's caption, saved by the Post Reader
- gist.github.com (Matt Shumer's magi-2-skill.md) — read 2026-12-01
- huggingface.co/sand-ai/MAGI-2-preview — read 2026-12-01
- finance.sina.com.cn (DeepTech write-up on Sand.ai's MAGI-2) — read 2026-12-01
- higgsfield.ai/blog (models and plans, 2026-10-13) — read 2026-12-01
- github.com/Gregory-Esman/ai-film-pipeline — found 2026-12-01
- github.com/EthanMcDonnell/claude-higgsfield — found 2026-12-01
