[README.md](https://github.com/user-attachments/files/37025521/README.md)
# Foxx Menu — Gorilla Tag (BepInEx 5, unofficial)

An unofficial, fan-made mod menu for Gorilla Tag (PCVR), built on BepInEx 5.
Not made or endorsed by Another Axiom.

## ⚠️ Read this before using it

- **This is not sanctioned by the developer.** Another Axiom's own modding
  stance treats mods that give an unfair advantage — speed, flight, noclip,
  and similar — as bannable, and that risk does not go away just because
  you're in a private or "modded" lobby. Players have reported bans from
  private-lobby modding too.
- **Use at your own risk, on your own account.** The author of this repo
  takes no responsibility for bans, lost progress, or anything else that
  happens from using it.
- **Only use this in lobbies where everyone present has agreed to it**, and
  never in a normal public lobby. Several features (noclip, fly, speed,
  wall climb) are a real advantage over other players if used against them
  without consent.
- This menu already tries to protect against that: it disables every
  feature and hides itself outside of a private or explicitly modded room,
  but that check is not a substitute for your own judgment.
- If you're currently banned, using any mod — even solo — carries a real
  risk of a longer or harsher ban once it lifts. Wait it out mod-free.

## What it does

A 3D menu attached to your left hand, opened by holding the left menu
button (Y). Touch buttons and sliders with your right hand like real
buttons.

**Movement:** Speed Boost (slider, 1x–5x), Long Arms (slider, 1x–5x), Fly,
Platforms, WASD keyboard movement, Wall Climb, Teleport.

**Visuals:** No Clip, Infinite Jump, Speed Boost, Low Gravity, Ghost Monke,
FPS Counter, Show Names, Player FPS, Mod Check.

**Misc:** No Leaves, Show Names, FPS Counter.

**Settings:** fly-speed setting, local texture-pack loader, "turn all off".

**Cosmetics (local-only — nobody else sees these):** Fox Ears, Fox Tail,
Rainbow Glow.

**Camera:** a desktop-only third-person/selfie view. It never changes what
you see in the headset.

**Sandbox / Sounds:** spawn local props and a blaster/bomb toy, and play
your own sound files from a folder — all local to your own game.

## Setup

1. Install BepInEx 5 for Gorilla Tag.
2. Build `Plugin.cs` into a DLL (see `build.bat` for a no-Visual-Studio way
   to do it against your own game install) and put it in
   `BepInEx\plugins`.
3. Launch the game and join a private or modded lobby.

## Known limitations

- Untested against the current live game build — some game-internal names
  (fields, transforms) can change between updates and may need fixing.
- Mod-check and player-FPS readouts only show what another player's game
  chooses to announce; they're not proof of anything.
- Texture packs only replace a texture whose file name matches exactly.

## License / contributions

Feel free to fork and adapt for personal use. Please keep the risk warning
above if you redistribute it.
