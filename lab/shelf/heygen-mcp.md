---
tool: HeyGen MCP
does: "HeyGen's hosted MCP server (OAuth sign-in, uses plan credits) whose create_model_video tool runs the heygen-video-1 model: text, image or reference to video, 5 to 15 second clips; a rough Blender render can go in as a reference video so the finished clip keeps its camera move"
verdict: shelf
verdict_note: "paid plan needed; keeping a building's true shape is untested"
come_back_when: "Charles says yes to $29/month (Creator) for one test run on a white-box camera move; if a free account turns out to reach heygen-video-1, a free watermarked try comes first"
blocks: [16, 17]
brief: heygen-mcp
report: finished-camera-move-heygen
reviewed: 2026-12-08
draft: false
gives: [a finished-looking video clip from a rough 3D render, a camera move kept from a reference video, text and image to video]
needs_beside: [a HeyGen paid plan, a rough render from Blender, a style image or prompt, a rubric to check the shape held]
waits_on: ["price: $29/month"]
stack_parts: [chats, kids-ed, s06, s07, b16, b17]
reusable_idea: "Plan the camera move in rough 3D and let a video model only paint the finish, instead of asking the model to invent the move"
could_unlock: "Afterward you could turn a white-box camera move from blender-workbench-whitebox into a finished-looking 5 to 15 second clip from a chat, with the building checked against the grey frames by a b17 rubric, giving building previews and kids-ed explainers a finish pass without the lighting and materials a full render needs (chats, kids-ed, blender-workbench-whitebox, s06, s07, b16, b17), once Charles says yes to $29/month and a test shows the shape holds (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (Creator still $29/month; free plan does not list HeyGen Video 1; MCP clips now 5-30 s) · Desk review, no hands-on test (finished-camera-move-heygen report)
- 2026-12-01 · Shelf · Discovery, unattended (heygen-mcp)
