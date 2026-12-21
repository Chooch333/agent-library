# Game quality playbook

*Read by Game Maker step 1, after the kit. Short rules a build follows so a game looks good and runs smoothly the
first time the boys see it. Each rule cites the field note, lesson or decision it comes from (Project State,
total-harness). Where this file and `SKILL.md` or the kit README differ, they win until Charles changes them.
Grown by the Gaming Lab harvest; a rule changes only when a newer note or Charles says so.*

## 1. Look at it before they do
1. Never hand over a game Claude has not watched running on its real target: a browser for web games, Roblox Studio
   for Roblox. Compile checks and bot runs prove it runs, not that it looks right. (TH-836, TH-828, TH-832)
2. Roblox and real-model builds: show one small piece first (one character, one vehicle) and get a yes before
   building the rest. Arcade web games still one-shot (SKILL.md step 2). (TH-836, TH-832)
3. Web games: screenshot every scene in headless Chrome (software WebGL), then once more under 6x CPU throttling with
   touch emulation, to find faults (blank or black frames, touch controls missing, buttons off-screen). It never
   judges smoothness: the software renderer is slow by design. Run `node tools/check-game.mjs` until it prints OK
   and read `window.__arcade` for errors and slots loaded. This is a look check, not the robot playtest; with no
   code workspace, say so. (TH-690, TH-784, TH-799, TH-785)

## 2. Graphics route: what to model, what to build in code
4. Heroes get a real model in their slot: Character maker, free Roblox Toolbox models, CC0 props, or Meshy only with
   Charles's say-so (moves: TH-255; picture as given: TH-253). Load it through `A.slot(name, codeShape, {height})`
   and always write the code-shape fallback. The model file lives in the game folder or inside the file, never on
   another host (kit rule: no other CDNs). Clip names `idle/walk/run/jump` only, so `A.rig` plays them. Stacked
   primitives as heroes get called "horrible". (TH-837, TH-831, TH-828)
5. Code shapes are for set dressing: ground, roads, ramps, walls, round trees, sky. Chunky and bright is fine there.
   (TH-831)
6. Code-built characters have a ceiling; when the boys ask for "a Mona Lisa", the next jump is real models, not
   another shader pass. (TH-816, TH-809, TH-817)
7. Glow and film effects: clamp bad pixels (NaN/Inf) before bloom, keep the sun disc below the bloom overflow level,
   and hide glowing things from any reflection camera, or the screen goes white or black after a while (headless
   tests never show it). Nothing that redraws the world every frame (a live sea or ship reflection) on touch
   devices. (TH-686, TH-685, TH-689, TH-785)

## 3. Keep it smooth on family devices
8. A loading screen with progress and an on-screen error line from the first version; never a blank black screen.
   Needed, but not enough on its own (see rule 9). (TH-790, TH-683)
9. Model weight budget: cut polygons and shrink textures (about 1K) before a model goes in. No Draco or KTX2 decoders
   (they load from outside). About 100 MB of models and textures stored as base64 text failed to load on a family
   device. (TH-683, TH-785)
10. Repeated set dressing (trees, coins, streaks) uses one geometry and one material, instanced. Never rebuild
    geometry every frame; dispose of what is removed. Keep triangles in view well under the ~1M that made the family
    iMac choppy. Don't change light or shadow count mid-game (every material recompiles); build heavy things (grass,
    decals) after the first frame or in chunks. (TH-785, TH-799, TH-612)
11. "Fast on Claude's machine" is not "loads on theirs" (2-7 s in the test browser, failed on a family device).
    Check on a real device when one is linked, and say when it wasn't. (TH-683)

## 4. Roblox (only when the build is in Roblox; not the arcade kit, and Game Maker's Launch does not apply)
12. Look: Roblox-cartoony, not realistic. Real models for things, bright chunky code shapes for the world. (TH-831)
13. Roblox work runs in Claude Code on the family PC (Elliott's laptop or the home desktop), connected to Studio's
    MCP server through Quick connect (Claude Code CLI): it builds, playtests and screenshots inside Studio. Each PC
    keeps `references/roblox-claude-md.md` as its CLAUDE.md. A cloud chat working Roblox says so and hands the
    build to that lane. (Charles, TH-843; TH-840, TH-830)
14. Fallback only, on a PC not yet connected: computer use in Studio: save the place to a file first; paste code into a Script's editor, not the
    command bar; move instances with code, not Explorer drags; hands off the mouse and the laptop plugged in.
    Step-by-step method: lesson TH-846. (TH-838, TH-829)
15. Free Toolbox models only ("Limit to Free Only"); strip their scripts before Play; avoid models named after real
    brands or characters. (TH-831)
16. People-shaped characters (like the Bros): real Roblox avatars from a HumanoidDescription with catalog hats and
    hair, not Parts. Not yet proven; test one first. (TH-832, TH-837)
17. Walking animation is Claude's weak spot; prefer things that roll, drive or float. (TH-831)
18. Publishing order: publish (private) -> icon 512x512 and thumbnail 1920x1080 -> passes -> Playtest with up to 10
    friends -> public (account age and an age check, a parent step). (TH-834)

## 5. Which engine
19. A kid's idea that names Roblox goes to Roblox; don't argue it back to the web. (TH-827)
20. Kit 2 / WebGPU waits for its fire test (Build 80 plan). It is for new games only, with the WebGL 2 fallback, never
    pasted over a kit-1 import map; live games never move. Never import three a second time. (TH-179)
21. Godot web builds were choppy on the family iMac. Choose Godot only when a note proves it on that machine. (TH-612)

## 6. What the boys reject, and what works
22. Invented idea lists. When there is no idea yet, ask for a screenshot of a real game he plays, copy its layout,
    let him add the twist, and use 2-4 tappable choices; never ask him to name games. A "New game:" with an idea
    still one-shots. (TH-839, TH-826)
23. Slow builds with nothing to see: he stops them. Show something within minutes. (TH-829)
24. Extras he didn't ask for (Elliott cut the base lock and pool noodle). Build his design; offer extras in one
    line. (TH-833)
25. "Good but not great" ends a game. Quality is judged on looks first, then feel. (TH-809, TH-828)
