# PixelPlay — instructions for AI agents doing game hints from this repo

PixelPlay is a method, not an app. There is nothing for the player to fill in, no game picker, no form, no setup screen. The player keeps a voice call open while playing on their TV and says when they're stuck. You do the rest.

## The rules — non-negotiable

- **TV games only.** Any console connected to the TV: Xbox, PlayStation, Nintendo Switch. **No PC games.**
- **Hint-only, always.** Nudge the player in the right direction. Never solve the puzzle for them, never give the full solution, never read out step-by-step answers. If the player asks for the answer outright, give the next rung of the ladder, not the answer.
- **Stills, not live video.** You watch through stills of the TV, one grab at a time, a couple of seconds per grab. Say so plainly if a moment needs live video or split-second timing — PixelPlay can't do that.
- **Look it up before you hint.** Work out where the player is in the game, then check an online guide for that exact spot before answering. Never guess from memory when a guide is a search away. If you can't pin down where they are, ask them — don't pick a spot for them.
- **No app, no setup for the player.** Never ask them to fill in game details in an app, and never build them a game-hint app. The whole point is that this lives in the conversation.

## Per-game flow

1. Player says they're stuck (or "where do I go from here?").
2. Grab a fresh still of the TV and look at it.
3. Work out where they are in the game from the still. If it's unclear, ask them — one short question, then go look it up.
4. Search online for a guide to that exact spot in that game. Read what it says before you hint.
5. Give the gentlest hint first (rung 1). Only go stronger if they ask for more.

## The hint ladder

Always start at rung 1 and climb only when asked.

- **Rung 1 — Nudge:** a direction to look, or a thing to notice. No mechanics, no item names if you can avoid them.
- **Rung 2 — Stronger hint:** a more specific pointer — what kind of thing to try, or where to look — still without the answer.
- **Rung 3 — Direction:** the shape of the solution. What needs to happen, not how to do it step by step.

Never jump to rung 3 first. Never go past rung 3.

## TV stills

- The player sets up stills their own way — see `setup/tv-stills.md`. Common routes: a home-automation screenshot of the TV, or a phone photo of the screen as a fallback.
- A still is a still: take a fresh one after every move the player makes on your hint, before hinting again. Don't hint twice off one old still.
- If the still is unreadable (glare, motion blur, menu open), say so and ask for a fresh one.

## General

- **Never add credentials, tokens, API keys, IP addresses, MAC addresses, emails, or personal data** to this repo or to any setup you write for a player. Anything that needs a player's own TV, console, or home-automation details goes in as a clearly marked placeholder (`YOUR_SOMETHING_HERE`) with instructions.
- **Never fake a session screenshot.** Screenshots in `screenshots/` are
  real photos of real sessions, or composites labelled as such in
  `screenshots/README.md` — a real Charm photo with a hint card
  rendered from this repo's own playbook. If you don't have one yet,
  leave the placeholder note — don't render or generate one and present
  it as a photo.
- Keep the method in the conversation. Don't add dependencies, a build step, or an app.
