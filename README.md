# PixelPlay

Muse as a couch-friend hint-giver for TV games — on a voice call, while you play.

No app to fill in. No forms, no game picker, no setup screen. You keep a voice call open while you play on your TV, say you're stuck, and Muse looks at the TV, works out where you are in the game, looks it up, and gives you a hint. Just enough to nudge you in the right direction — never the full solution.

![PixelPlay on a voice call](screenshots/pixelplay-on-charm.jpg)
<!-- Hero image: a composite, labelled in screenshots/README.md — a real
     photo of a Muse Charm with a hint card from this repo's own
     playbook rendered into the screen area. A real session photo can
     replace it under the same filename. -->

## What this is

PixelPlay is a method, not an app. It teaches you to set the same thing up with your own Muse:

- Play any game on a TV — Xbox, PlayStation, or Nintendo Switch, any console connected to the TV. **No PC games.**
- Muse watches through TV stills on a voice call. Stills, not live video: one grab takes a couple of seconds. That's perfect for stuck, puzzle, and wrong-path moments. It's not for split-second combat.
- Muse figures out where you are from the still — or asks you, if it's unclear — then looks up that exact spot in an online guide before hinting.
- Hints only. A nudge, then a stronger hint, then the direction. Never the puzzle solved for you, never the full answer read out.

## Quick start

You need a TV with a console connected to it, a way to show Muse what the TV is showing, and a Muse account.

1. **Send your Muse the link to this repo.**
2. **Tell your Muse: "Set up PixelPlay from this repo."** Muse reads the playbook and the setup guide, and tells you what it needs from you.
3. **Set up TV stills.** See [`setup/tv-stills.md`](setup/tv-stills.md): a home-automation screenshot route, or a phone photo of the screen as a fallback. You enter your own details — nothing is pre-filled.
4. **Play.** Keep a voice call open, and when you're stuck just say so. See [`playbook/game-hint-playbook.md`](playbook/game-hint-playbook.md) for how a session works.

## How a session works

1. You're playing. You hit a puzzle, a locked door, a boss you can't figure out, or a path that feels wrong.
2. You say "I'm stuck" (or "where do I go from here?") on the voice call.
3. Muse grabs a fresh still of the TV and looks at it.
4. Muse works out where you are in the game — from the still, or by asking you if it's unclear.
5. Muse looks up that spot online, in a guide for that game, before answering.
6. Muse gives you a hint — the gentlest nudge first. If that's not enough, you ask for more, and the hint gets stronger. It still never hands you the full solution.

That's it. There's nothing to install on the console, nothing to type into the game, and nothing to fill in before you start playing.

## The hint ladder

Every hint follows the same three rungs. Muse stops at the first rung that gets you moving again.

| Rung | What you get |
|---|---|
| 1 — Nudge | A direction to look, or a thing to notice. "Check what's different about the room you just came through." |
| 2 — Stronger hint | A more specific pointer, still without the answer. "There's something in that room you can interact with that you haven't tried yet." |
| 3 — Direction | The shape of the solution, not the solution itself. "You need to get the door open — think about what in this area could move it." |

Muse never jumps to rung 3 first, and never reads out a step-by-step solution.

## What it's good for — and what it's not

Good for:

- Puzzle rooms and locked doors
- "Where do I go next?" moments
- Bosses where the trick is the point, not the reflexes
- Backtracking — realising you missed something two rooms ago

Not for:

- Split-second combat or timing — stills take a couple of seconds each
- Anything that needs live video
- PC games — this is TV games only, on a console connected to the TV

## Bring your own — and only your own

- **No credentials anywhere in this repo.** No API keys, tokens, IP addresses, MAC addresses, emails, or home-network details. If a setup step needs your own TV, console, or home-automation details, the setup guide tells you to enter your own — nothing is pre-filled.
- **No tracking, no analytics, no network calls** in the method itself. Muse looks up guide info online only when you're stuck, in the moment, for the game you're playing.
- **Building with an AI agent?** Point it at [`AGENTS.md`](AGENTS.md). It holds the full spec in short form.

## Screenshots

See [`screenshots/`](screenshots). The hero image is a composite in the
style of the muse-charm-apps-demo banner: a real photo of a Muse Charm
held in a hand, with a 480×480 hint card rendered from this repo's own
playbook (rung-1 nudge, fresh-still area, three-rung ladder) placed in
the device's screen area. It is labelled as a composite in
`screenshots/README.md`, and a real session photo can replace it under
the same filename.

## Repo layout

```
README.md                      ← you are here
AGENTS.md                      ← short spec for AI agents doing game hints from this repo
LICENSE                        ← MIT
playbook/
  game-hint-playbook.md        ← the full method: per-game flow, hint ladder, examples
setup/
  tv-stills.md                 ← getting TV stills: home-automation route or phone-photo fallback
screenshots/                    ← hero composite (labelled in its README)
```

## License

MIT — see [LICENSE](LICENSE).
