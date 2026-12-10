# Getting TV stills

PixelPlay watches through stills of the TV — one grab at a time, a couple of seconds per grab. This guide covers the two routes that work. Pick the one that fits your home. There is no third route to set up, and no hardware to buy for PixelPlay itself.

**Nothing in this guide is pre-filled.** Every place that needs your own details is a clearly marked placeholder (`YOUR_SOMETHING_HERE`). No IP addresses, no credentials, no personal data belong in this repo or in anything you share from it.

## Route A — Home-automation screenshot (best, when you have it)

If you already run a home-automation system that can see your TV — for example Home Assistant — use it to capture the screen.

1. **Find your TV in your home-automation system.** It will appear as a media-player or camera entity for your TV. Use your system's own discovery — don't type in an address from memory.
2. **Use its screenshot / snapshot service.** Most TV integrations expose a way to grab the current screen as an image. Run it once by hand first and check the image actually shows the game, not a blank screen or a menu.
3. **Give Muse a way to call it.** However your Muse reaches your home — a local bridge, a helper service, a script you run — wire that one screenshot call through it. Muse needs exactly one thing: "give me a fresh still of the TV." It doesn't need power controls, volume, or anything else for PixelPlay.
4. **Test the loop.** Play the game, ask Muse for a still, and check the image is readable: no glare, no motion blur, the HUD legible. If a still comes back blank or frozen, the integration is showing a cached frame — fix that before your first session, or fall back to Route B.

Tips:

- A still is only useful if it's fresh. Take a new one after every move the player makes on a hint, before hinting again.
- If the TV is off or on the wrong input, the still will show that — say so, and get the game back on screen first.
- Keep this route to screenshots only. PixelPlay doesn't need to control the TV.

## Route B — Phone photo of the screen (fallback, always works)

If you don't have a home-automation route, a phone photo does the job.

1. **Point your phone at the TV** and take a photo of the screen, straight on, filling the frame. Avoid glare from lamps and windows — angle the phone slightly, or dim the light behind you.
2. **Send the photo to Muse** in the voice call / chat, the same way you'd send any photo.
3. **Muse reads the photo as the still** and hints from it, exactly as in Route A.

Tips:

- Hold still for a second — motion blur is the usual reason a photo is unreadable.
- If the game is dark, the photo will be dark too. Brighten the room a touch, or take the photo a little closer.
- One photo per hint, same as one still per hint. Don't reuse an old photo after you've moved.

## Which route to pick

| | Route A: home automation | Route B: phone photo |
|---|---|---|
| Setup | Some — you need a system that can see the TV | None |
| Speed | A couple of seconds per still | As fast as you can take a photo |
| Quality | Clean, direct capture | Depends on glare and angle |
| Best for | Regular sessions, hands-free play | First try, or when Route A isn't available |

Start with Route B for your first session. Move to Route A when you want the stills to be hands-free.

## Troubleshooting

- **Still is blank or black:** the TV is off, on the wrong input, or the game is paused on a black loading screen. Get the game visible, then take a fresh still.
- **Still is frozen / identical to the last one:** the integration is returning a cached frame. Restart the capture, or switch to Route B for that session.
- **Still is unreadable:** glare, blur, or the camera angle. Retake it — straight on, steady, no bright light behind the phone.
- **Muse can't tell where you are:** say the area name out loud, or what the screen says at the top. One short answer is enough — then Muse looks it up and hints.

## Placeholders you'll fill in

Depending on your route, you may need to enter your own:

- `YOUR_TV_ENTITY_ID` — your TV as your home-automation system names it (Route A only)
- `YOUR_HOME_AUTOMATION_URL` — how your Muse reaches your home system, if it uses one (Route A only)
- `YOUR_MUSE_CHAT_OR_CALL` — the voice call you play on (both routes; nothing to configure, just keep it open)

None of these go in this repo. They live in your own setup, and you share them with nobody.
