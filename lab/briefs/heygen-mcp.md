---
title: "Blender Rough Shot to Rendered Camera Move - HeyGen MCP"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [heygen-mcp]
brief_url: ""
draft: false
---
# Blender Rough Shot to Rendered Camera Move - HeyGen MCP

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post, a video post read from its caption only: this brief never describes what the video shows. The caption says: rough out a shot in Blender with simple shapes, send it through the HeyGen MCP, and get back the exact camera move, fully rendered. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **Charles says yes to $29/month (HeyGen Creator plan) for one test run on a white-box camera move; if a free account turns out to reach heygen-video-1, a free watermarked try comes first.** Nothing in the tech itself stops Claude using it: HeyGen runs a hosted MCP server that Claude and Claude Code can connect to with a sign-in, no key to handle.

## What it is

- **HeyGen MCP** is HeyGen's hosted MCP server. Claude (as a custom connector) or Claude Code connects to it and signs in with OAuth; calls use the plan's own credits with no separate API bill. (Published: HeyGen MCP docs)
- **The video tool:** `create_model_video` runs HeyGen's own video model, heygen-video-1, in three modes: text to video, image to video, and reference to video. Reference to video takes several reference images, videos and audio clips together (up to 15 in all per the MCP docs; HeyGen's launch post says 9 images, 3 videos and 3 audio clips). Reference videos must be between 1:4 and 4:1 in shape. (Published)
- **Clip length:** 5 to 15 seconds per clip through the MCP; longer clips need HeyGen's web API. Files are uploaded first with an upload tool, then named in the call. (Published)
- **The model:** HeyGen Video launched 2026-09-30, built on MiniMax's H3 model. API price $0.02 per second, 480p to 2K, with seeds for repeatable results. The launch post said it was not yet in the web app. (Published: HeyGen blog)
- **The pattern in the post:** a rough Blender render (grey shapes, the camera move already animated) goes in as a reference video with a text or image style, and the model paints a finished shot that keeps the move. (Published from the caption; Assumed that reference to video is the mode used)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| HeyGen MCP (heygen-video-1, reference to video) | Shelf | Charles's yes to $29/month for one test run on a white-box camera move (a free try first if the free plan reaches heygen-video-1) |

## Where it fits

- Harness steps: s06 Make on screen (a styled finish over a rough render; the camera move comes from Blender, so it is planned, not left to the model) and s07 Check on screen (the finished clip is judged against the grey render). (Assumed)
- Blocks: b16 One skill per tool pack (a skill for the Blender-to-HeyGen hand-off) and b17 Rubric per domain (judging whether the building stayed true). (Assumed)
- Stack parts: `chats` (the connector lives in chat), `kids-ed` (short finished clips for explainers from simple Blender scenes). (Assumed)
- It sits after the shelf rows `blender-workbench-whitebox` and `claude-blender-assets`: those make the rough shot, this would finish it. (Assumed)
- It would replace: nothing that runs today; it would be a new last step. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running. Connecting needs a HeyGen account; the free plan gives three watermarked videos, and the launch post does not say the free plan reaches heygen-video-1.
- **Later (Tech Scout, Inferred):** (1) a finish pass after the white-box move: rough shot in Blender, finished clip back, grey and finished frames compared side by side by a rubric (b17) before anyone sees it (s06, s07); (2) the same hand-off from a model drawn in pascal-editor, so a plan becomes a walk-around clip without a full render, once that model's export is proven; (3) a second route kept beside it, Seedance through Magnific, both marked "needs R&D" until a test shows which keeps a building's shape better. Left out: talking-avatar videos, HeyGen's main use, which no part of the stack asks for.
- **Cannot:** keep a building's exact shape: the model repaints every frame, so walls, windows and proportions can drift (Assumed). Hold long on-screen text or fast soft motion steady: HeyGen's own post names these as weak spots (Published). Make more than 15 seconds in one call through the MCP (Published).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude, from a chat, after building the rough shot in Blender. (2) Which job: turning a white-box camera move into a finished-looking clip. (3) Which plan: the cheapest paid plan that lists HeyGen Video, Creator at $29/month, for one month's test.

## What we checked

The saved post caption (a video post: caption only). Read today: HeyGen's MCP docs (setup for Claude and Claude Code, the tool list, `create_model_video` and its limits), HeyGen's launch post for HeyGen Video (2026-09-30, updated 2026-10-20), HeyGen's pricing page (Free $0, Creator $29/month with 600 credits and 1080p, Pro $49, Business $149), and an independent comparison by RuntimeWire (2026-10-23) where HeyGen's reference to video beat Kling on camera orbits and tracking shots in 11 of 12 tries; that test used text prompts and AI judges, not Blender references, so it says little about holding a building's shape. Two outside builds (below) from built-in search. HeyGen Video is two months old; the MCP route to it is newer still. Tech Scout was seated on this brief on 2026-12-01 (full mode, run in the filing session itself rather than a separate helper) and wrote the "Later" line and the shelf row's `could_unlock`.

## What else does this job

- **Seedance 2.5 through Magnific** with the Blender MCP: the same rough-shot-to-finished-clip pattern with a different model (finding 1 below). Not priced today. (Published)
- **Kling and other reference-to-video models:** the RuntimeWire test compared Kling directly. (Published)
- **Rendering the real scene** with Eevee or Cycles (shelf row `blender-eevee`): exact geometry, slower and needs real materials and lighting. (Assumed)
- What Claude does today without it: grey white-box motion previews from Blender (shelf row `blender-workbench-whitebox`).

## What others are building with it

1. **Curious Refuge, 2026-10-16:** a tutorial joining the Blender MCP and Claude Desktop to block out an animatic, then sending it to Seedance 2.5 through Magnific for a finished shot, with a starter kit. Same pattern, different video model. Shown working: yes, in a video tutorial. https://curiousrefuge.com/blog/how-to-control-ai-videos-with-blender-and-claude (Published)
2. **MindStudio, 2026-06-14:** a written guide to a Claude Code plus HeyGen MCP pipeline for talking-avatar videos. Older setup (a local package with an API key) than HeyGen's current hosted sign-in. Shown working: described; not seen. https://www.mindstudio.ai/blog/ai-video-production-workflow-claude-code-heygen-mcp (Published)

## Requirements check

arch-renders (from lab/speed-run.md):

| Requirement | Met? | Note |
|---|---|---|
| 1 Standard camera paths | Partly | The camera path comes from Blender; HeyGen only has to keep it. Whether it does is a test question. (Assumed) |
| 2 Storyboard | No | Not this tool's job. (Assumed) |
| 3 Motion menu | No | Not this tool's job. (Assumed) |
| 4 Graphics quality, photo-like | Partly | Photo-like finish is the point; keeping the building's true shape is the risk. (Assumed) |
| Conventions (titles, callouts) | No | Text on screen is a named weak spot. (Published) |

family-arcade and game-dev: not this tool's job. (Assumed)

## Risks and cover

- **Shape drift:** the model may change the building it was given. Cover: judge every clip against the white-box frame with a rubric (b17); keep the Blender render as the record. (Assumed)
- **New model:** two months old, weak on long text and fast soft motion by its maker's word. Cover: short clips, titles added afterwards in an editor. (Published)
- **Money:** Creator is $29/month; credits run out. Cover: one month, one test, then cancel unless Charles says otherwise. (Published for price; Assumed for cover)
- **Sign-in:** OAuth to a HeyGen account opens that account's credits to the chat. Cover: a plan with no stored overage, and the connector removed after the test. (Assumed)

## If adopted

What gets built: a skill that renders a white-box camera move in Blender, uploads it to HeyGen with a still and a short style prompt, and returns the finished clip beside the grey one. Dollars: $29/month for Creator. His hours: about 10 minutes to make the HeyGen account and approve the connector sign-in (Assumed). Proof of done: one 10-second orbit around a simple massing model comes back finished, with the camera on the same path and the building the same shape as the grey render.

## Test run, if we do one

- The one test problem: a 10-second orbit around a grey massing model from Blender, sent as a reference video with one style image; check the move and the shape against the grey render frame by frame.
- Input: a Blender white-box render (made with the existing shelf tools) and one style still.
- Variants worth comparing: reference video only against reference video plus a style image; HeyGen against the Seedance route.
- Questions only a test can settle: does the camera path hold; how far does the building drift; how many credits one clip costs; can the free plan reach heygen-video-1 at all.
- Run place: the chat workspace (Blender render there; HeyGen through the connector).

## Sources

- The shared X post's caption, saved by the Post Reader
- developers.heygen.com/mcp/overview and /mcp/claude-code — read 2026-12-01
- heygen.com/blog/reference-to-video-ai and heygen.com/models/heygen-video-1 — read 2026-12-01
- heygen.com/pricing — read 2026-12-01
- runtimewire.com/article/head-to-head-heygen-video-reference-to-video-vs-kling-video — read 2026-12-01
- curiousrefuge.com/blog/how-to-control-ai-videos-with-blender-and-claude — read 2026-12-01
- mindstudio.ai/blog/ai-video-production-workflow-claude-code-heygen-mcp — read 2026-12-01
