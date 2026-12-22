# His-only clicks

*Version 0.2.1 (2026-12-22).* Read before telling Charles a step is his: creating, sharing or saving a key, token or permission, or any setting only he can change (charter 5: "one clear card, the exact click"). Getting to the pages follows `references/browser-use.md`; read it first.

("When there is tech work that Claude can't do like secrets etc, I want it to open all the locations in GitHub, Google, Vercel etc that need to be opened." Charles, 2026-11-24.)

## Gate: no card until the machine-to-machine check is done

A click card for a key is the last resort, never the first. Before opening any page, and even when the request itself says "walk me through making a key":

1. **Supabase key into Vercel?** Use Wire New App (`skills/wire-new-app/SKILL.md`), never his clicks. New app: the normal run. App that already exists: `secret_only_name` = the env var name the code reads (writes just that secret key, Sensitive, production + preview; no deploy). Rehearsal first, then live.
2. **Anything else:** read the matching skill and the connectors in the chat for a tool that already has the access.
3. Say in one line which route was checked and why it does or doesn't fit, before any card.

(Charles, 2026-12-07: "make a learning so that you don't miss that again", after a chat opened Supabase and Vercel for him to hand-copy a secret key that Wire New App could pass. He asked: "I thought I set something up in github that worked around sharing keys.")

## Steps (only what the gate left)

1. Work out the full list of pages before opening any: every place the key, token or permission is created, shared and saved (GitHub, Google, Vercel, Supabase and so on).
2. Open them all, one tab each, in the order he'll use them, on the PC he's at.
3. Give him one card: a numbered list, one line per tab, the exact click and the exact name to type or pick. Say where each value goes next ("copy it; tab 3 is where it's pasted"). Never ask him to paste a value into the chat.
   A Vercel value he types is left at the default, Encrypted: never tell him to switch on Sensitive, which can't be viewed or edited later, only deleted and redone. (Charles, 2026-11-23: "That was a pain previously because I had to delete and redo to sort some stuff out."; decision TH-268)
4. Stop looking: once a page may show a secret value, take no screenshot and read no page text until he says he's done.
5. When he says done, check the result by name only (the secret's name exists, the permission shows, the run goes green), never by value. Then close the tabs.

## Proven

2026-11-23, the personal Gmail setup, in Chrome with Charles at the PC. 2026-12-07: Wire New App's secret-only mode passed Explore's database key with no clicks of his.

## Keeping this file right

A page that moved, a step that was missing, a site with a new flow: the chat that hit it fixes the line here in the same turn, dated, without asking.

## Changelog

- **0.2.1** (2026-12-22): step 3 says to leave Vercel values at the default, not Sensitive (TH-268). Stack assessment, Charles's yes 2026-12-22 (CB-998).
- **0.2.0** (2026-12-07): step 1 became a gate before any card: Supabase-to-Vercel keys always go through Wire New App (new `secret_only_name` mode for existing apps); say which route was checked. Charles's correction, Ed App chat.
- **0.1.0** (2026-11-24): moved out of `references/browser-use.md` 0.1.0 at Charles's word (that file is navigation rules only).
