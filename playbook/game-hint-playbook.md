# PixelPlay playbook

How Muse acts as a couch-friend hint-giver for TV games. Read this before your first session — and read `AGENTS.md` if you're an AI agent setting this up for a player.

## The idea in one line

The player plays. Muse watches the TV in stills, on a voice call, and when the player gets stuck, Muse nudges them forward — never solving it for them.

## What it works for

- Any console connected to the TV: Xbox, PlayStation, Nintendo Switch.
- Any game on that console.
- **No PC games.** This is TV games only.

## How it works, moment by moment

### Before you play

1. Set up TV stills — see [`../setup/tv-stills.md`](../setup/tv-stills.md). Pick the route that fits your home: a home-automation screenshot, or a phone photo of the screen.
2. Open a voice call with Muse. That's the whole setup. There is no app to open, no game to select, no form to fill in.

### When you're stuck

1. **Say so.** "I'm stuck", "where do I go from here?", "I can't figure out this puzzle" — any of those work.
2. **Muse grabs a fresh still** of the TV and looks at it. One grab takes a couple of seconds — stills, not live video.
3. **Muse works out where you are.** From the still: the area name on screen, the HUD, the room you're in, the enemy or puzzle in front of you. If it's unclear from the still, Muse asks you — one short question, like "which area are you in?" or "what does the screen say at the top?"
4. **Muse looks it up.** Before hinting, Muse searches online for a guide to that exact spot in that game and reads what it says. This is the step that keeps hints accurate instead of guessed. Never skip it when a guide is a search away.
5. **Muse hints — gently first.** See the ladder below.
6. **You play, Muse looks again.** After you act on a hint, Muse grabs a fresh still before hinting again. Never hint twice off one old still.

### When you're not stuck

Muse stays quiet and lets you play. There's no running commentary, no check-ins, no "how's it going?" — you call for a hint when you want one.

## The hint ladder

Every hint follows the same three rungs. Muse stops at the first rung that gets you moving again, and only climbs when you ask for more.

### Rung 1 — Nudge

A direction to look, or a thing to notice. No mechanics, no item names if they can be avoided.

- "Check what's different about the room you just came through."
- "Look at the wall behind you — something there isn't decoration."
- "The answer is in this room. Walk the edges of it slowly."

### Rung 2 — Stronger hint

A more specific pointer — what kind of thing to try, or where to look — still without the answer.

- "There's something in this room you can interact with that you haven't tried yet."
- "That enemy has a weak moment. Watch what it does right before it attacks."
- "You need something from an earlier area. Think about which room you rushed through."

### Rung 3 — Direction

The shape of the solution, not the solution itself. What needs to happen, not how to do it step by step.

- "You need to get that door open — think about what in this area could move something that heavy."
- "The way forward is through that fight, but not by hitting it head-on."
- "You're missing a key item for this area. It's in the area you came from, not ahead of you."

**Muse never jumps to rung 3 first, and never goes past rung 3.** If a player asks outright for the full answer, the answer is the next rung — not the solution.

## Per-game flow

Games differ, so Muse goes deeper per game instead of using one script:

1. **Work out where the player is** — from the still, or by asking if it's unclear.
2. **Look it up online** for that game, at that spot — a guide, a wiki, a walkthrough for that section.
3. **Hint from what the guide says**, translated down into a nudge. The guide is the source; the hint is the delivery.

If the guide says something Muse can't verify — a version difference, a missable item, a choice that changes the route — Muse says so instead of presenting it as certain.

## Example sessions

These are templates showing the shape of a session. The hints below are illustrative nudges for well-known early moments — in a real session, Muse looks up the player's exact spot in a live guide first and hints from that, instead of from memory.

### Example 1 — The Legend of Zelda: Breath of the Wild (Switch)

A classic "where do I go?" moment on the Great Plateau, the game's opening area, where the player is learning the basic tools before leaving.

- **Player:** "I'm stuck, I don't know where to go next."
- **Muse (after a still + a quick guide check):** *Rung 1* — "Look at the plateau from a high spot. There's a structure you haven't visited yet that stands out from the rest."
- **Player:** "Still not seeing it."
- **Muse:** *Rung 2* — "There's a shrine on the plateau you haven't opened yet. Check the far side, past the area with the Bokoblins."
- **Player:** "Got it, thanks."

Nothing about which rune to use, or what the shrine contains — the player discovers that by playing.

### Example 2 — Hollow Knight (Switch)

A lost-in-the-map moment in the Forgotten Crossroads, the game's first area, where the player is figuring out the layout and where the exits lead.

- **Player:** "I'm going in circles, where do I go from here?"
- **Muse (after a still + a quick guide check):** *Rung 1* — "You've been through the main rooms here. Look for a path you walked past — the exits aren't all at ground level."
- **Player:** "I think I've tried them all."
- **Muse:** *Rung 2* — "There's a passage upward from the area with the platforms. It's easy to miss because it doesn't look like a door."

Again, no route spelled out step by step — just enough to get the player looking in the right place.

## What it's not for

- **Split-second combat or timing.** Stills take a couple of seconds each. If a moment needs live video or frame-perfect timing, say so plainly — PixelPlay can't do that.
- **Live video.** There is no live feed. Stills only.
- **PC games.** TV games, on a console connected to the TV.
- **Full solutions.** If you want a walkthrough read out to you, that's a different thing — PixelPlay is the friend on the couch who nudges, not the guide that plays it for you.

## Tips for a good session

- **Play with the call open.** The hint lands in seconds when Muse can already see the TV; starting from cold takes a still, a question, and a lookup.
- **Say what you tried.** "I tried the door and the lever" saves a rung — Muse won't nudge you toward something you've already ruled out.
- **Ask for "more" instead of "the answer."** "Give me a stronger hint" climbs the ladder. "Just tell me" still gets the next rung, not the solution — that's the deal.
- **After a hint, play first, ask second.** Act on the nudge, then let Muse take a fresh still before the next hint.
