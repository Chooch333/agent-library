---
title: "Rough Shot to Finished Camera Move - HeyGen MCP"
type: rd-report
brief: heygen-mcp
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [heygen-mcp]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Rough Shot to Finished Camera Move

## HeyGen MCP · HeyGen Video 1 (reference to video), checked 2026-12-08

**Test problem:** Re-check whether HeyGen's hosted MCP server can turn a grey Blender camera move into a finished-looking clip, what it costs today, and whether a free try is possible.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

HeyGen MCP is HeyGen's hosted MCP server. MCP (Model Context Protocol) is the plug-in standard that lets Claude call an outside service's tools. Claude, on the web, desktop or Claude Code, connects to it as a custom connector at `mcp.heygen.com` and signs in once with OAuth (a sign-in that hands over access without a key to copy) (Published, HeyGen MCP docs, read 2026-12-08). Its video tools run HeyGen's own video model, HeyGen Video 1, in three modes: text to video, image to video and reference to video. Reference to video takes up to 9 images, 3 videos and 3 audio clips; a rough Blender render can go in as a reference video so the finished clip keeps its camera move (Published for the limits; Assumed for the Blender use). HeyGen Video launched on 2026-09-30, so it is new and its hold on a building's exact shape is unproven; that is said once, here (Published, via the brief).

### How it runs

- **Where:** in HeyGen's cloud; Claude only sends the files and the prompt (Published).
- **Subscription cost:** Creator \$29 a month (\$24 a month paid yearly), 600 credits; Pro from \$49; Business \$149 plus \$20 a seat (Published, pricing page, read 2026-12-08).
- **Cost to run:** video calls use the plan's own credits; there is no separate API bill through the MCP (Published).
- **How Claude controls it:** the connector's `text_to_video`, `image_to_video` and `reference_to_video` tools, plus a status tool to fetch the result (Published). The brief named one tool, `create_model_video`; the docs now list three.
- **Needs:** a HeyGen account on a plan that includes HeyGen Video 1, the connector sign-in, and a rough render from Blender (Published for the plan; Assumed for the render).

## 02 Findings

The price gate is unchanged: Creator is still \$29 a month, the cheapest plan that lists HeyGen Video 1 (Published, today). Two facts moved since the brief. Clips through the MCP now run 5 to 30 seconds (was 5 to 15), so one call could cover a full 20 to 30 second piece. And the Free plan's list ("3 videos a month, watermarked", avatars and the video agent) does not include HeyGen Video 1, while the MCP itself is "available on all HeyGen plans"; so the free watermarked try the brief hoped for most likely cannot reach this model (Published, today; Assumed for the reading). No hands-on test fits: every call needs an account and plan credits. Verdict stays **Shelf**, gated on Charles's yes to \$29 a month for one test month.

**\$29** a month, Creator, 600 credits (Published, 2026-12-08)

**5–30 s** per clip through the MCP, up from 5–15 s (Published, 2026-12-08)

**9 / 3 / 3** reference images, videos and audio clips per call (Published, 2026-12-08)

### Inputs the workflow must supply

- A grey Blender render of the camera move (from the white-box shelf tools).
- One style image or a short style prompt.
- A rubric that checks the building's shape against the grey frames.

### Harness the Total Harness project needs to build

- A skill that renders the move, uploads it with a style still, and returns the finished clip beside the grey one (Assumed).
- A side-by-side check of grey and finished frames (block 17) (Assumed).

## 03 Experiment parameters

A desk review: the MCP docs and the pricing page were re-read today and compared with the brief.

**Test input:** HeyGen's MCP overview page and pricing page, read 2026-12-08.

**The test:** re-check plan prices, which plan reaches HeyGen Video 1, how Claude connects, the tool names, clip length and reference limits.

**Capabilities tested:** none hands-on.

**Capabilities not tested:** whether the camera path holds, how far the building drifts, credits per clip, and the free plan's real reach, because each needs a HeyGen account and plan credits (money and an account).

**Output:** none.

**Settings:** not applicable.

**Machines and versions:** Claude's cloud workspace, web reading only.

**What we measured:** today's published price, plan contents and tool limits.

**Side checks:** the `duration: "auto"` setting gives 8 to 15 seconds; a 16 to 30 second clip needs an explicit length (Published, read 2026-12-08).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

HeyGen MCP · Creator plan · read 2026-12-08 · **Verdict: Shelf**

- **Time:** not measured; no run.
- **Cost:** \$29 a month for one test month (Published).
- **Quality:** not tested; keeping a building's true shape is the open question (Assumed).
- **Verdict:** Shelf.
- **Verdict note:** No test fits for free: HeyGen Video 1 is listed from the Creator plan up. Shelf until Charles says yes to \$29 a month for one test run on a white-box camera move.

## 05 Use cases

### Now

- Nothing running (Assumed).

### Later

- A finish pass on a white-box camera move, grey and finished frames compared by a rubric before anyone sees it (Assumed).
- Short finished clips for Explore explainers from simple Blender scenes (Assumed).

### Cannot

- Keep a building's exact shape for sure: the model repaints every frame (Assumed).
- Hold long on-screen text or fast soft motion steady, by HeyGen's own word (Published, via the brief).
- Make more than 30 seconds in one MCP call (Published, 2026-12-08).

## 06 Requirements check (arch-renders speed run)

| Requirement | Answer | Path |
|---|---|---|
| Conventions (titles, callouts) | **No** | On-screen text is a named weak spot; add titles afterwards (Published, via the brief). |
| Storyboard | **Not this tool's job** | (Assumed) |
| Menu of motion pieces | **Not this tool's job** | (Assumed) |
| Graphics quality, photo-like | **Partly** | A photo-like finish is the point; shape drift is the risk (Assumed). |

family-arcade and game-dev: not this tool's job (Assumed).

## 07 Risks and cover

- **Shape drift.** Cover: judge every clip against the grey render with a rubric; keep the Blender render as the record (Assumed).
- **Money.** Cover: one month, one test, then cancel unless Charles says otherwise (Published price; Assumed cover).
- **Sign-in opens the account's credits to the chat.** Cover: a plan with no stored overage; remove the connector after the test (Assumed).

## 08 If adopted

- **What gets built:** the Blender-to-HeyGen skill and the shape rubric (Assumed).
- **Dollars:** \$29 a month for Creator (Published).
- **Charles's hours:** about 10 minutes to make the account and approve the connector sign-in (Assumed).
- **Proof of done:** one 10-second orbit around a simple massing model comes back finished, on the same camera path and with the same building shape as the grey render (Assumed).

## 09 Sources

- Discovery Brief: Blender Rough Shot to Rendered Camera Move - HeyGen MCP (`heygen-mcp`), 2026-12-01.
- [HeyGen MCP overview](https://developers.heygen.com/mcp/overview), read 2026-12-08.
- [HeyGen pricing](https://www.heygen.com/pricing?currency=usd), read 2026-12-08.
