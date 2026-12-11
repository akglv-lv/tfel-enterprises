---
name: wrap-up
description: End-of-session save so the next Claude session can catch up. Use when the owner says "wrap up", "save progress", "save this", "I'm done", "catch up the notes", or is about to close a session after real work.
---

# Wrap up a session

Goal: nothing learned or built in this session lives only in the chat or only on one computer.
Keep it short; the owner is a beginner, so do the steps yourself and tell them the result in 2-3 plain lines.

1. **Write down what happened.** In this repo's `CLAUDE.md`, add one dated line (YYYY-MM-DD, Pacific time) to the
   progress section (named "Progress", "History" or "Status log"; follow the order that section already uses). Say:
   what changed, any result or decision (with real numbers), and what's next or waiting on the owner.
2. **Update the status box.** If the repo's `CLAUDE.md` has a "Status at a glance" box, update its lines
   (Now / Next / Waiting on owner / Lives only on the PC) so they're true right now.
3. **Catch loose ends.** List anything made this session that is *not* in this repo: files on the owner's PC,
   accounts, bots running, settings changed in another app. Put each under "Lives only on the PC" in the status box,
   with its folder path, so a future session knows it exists.
4. **Save it to GitHub.** Commit with a clear message and push. Follow this repo's own branch rules in `CLAUDE.md`
   (some repos commit straight to `main`; otherwise use the session's branch). If the work is on a branch and not on
   `main`, tell the owner in one line, because new sessions start from `main` and won't see it until it's merged.
5. **The master list.** The list of all projects is `PROJECTS.md` in the `akglv-lv/trading-lab` repo. If this repo's
   one-line status there is now wrong and trading-lab is in this session, update that line too. If it isn't in this
   session, tell the owner: "next time, say `catch up` in trading-lab to refresh the master list."
6. Tell the owner, in 2-3 lines: what was saved, where, and anything that still lives only on their PC.
