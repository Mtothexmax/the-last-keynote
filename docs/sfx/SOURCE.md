# Where these sounds come from

- `pistol*`, `smg*`, `striker*`, `robotgun*`, `reload_*`, `empty`, `equip`, `magdrop`: real recordings from the
  Free Firearms SFX Library by Ben Jaszczak, CC0 (public domain),
  https://github.com/buddingmonkey/FreeFirearmsSFXLibrary. These are also the recordings in the RETROFLESHED Arsenal pack.
  Cut, compressed and layered for the game.
- `ingram*`: the PPSh (`P_30P`) from the same CC0 library, cut and equalised with `tools/ingram_sound.py`. Kept at 96 kHz for the slow motion. `ingram_slow` (one gun) and `ingrams_slow` (two): the slow motion sound, made by `tools/ingram_fit.mjs` from the `.json` of the same name in `tools/`: all of it is computed (noise, and clicks of two short hits over a 3.4 kHz tone, with a light phaser), no recordings.
- `ak*`: mixed for the game from `pistol*`, `smg*` and `robotgun*` above.
- `ricochet*`, `whizz` and the low layer in `striker*`: Firearms & Guns SFX Lite by VD Sounds,
  https://vdsounds.itch.io/firearms-guns-sfx-lite. Free to use inside a finished game, no credit needed.
  Do not pass these files on by themselves or as a sound pack, for example in a public repository.
- From Pixabay, Pixabay Content License (free to use and edit in a game, no credit needed, not to be passed on by themselves,
  for example in a public repository). All cut and levelled for the game:
  - `panic`: https://pixabay.com/sound-effects/people-029586-crowd-in-panic-66480/
  - `alarm`: https://pixabay.com/sound-effects/city-school-fire-alarm-loud-beepflac-14807/
  - `applause` (AI generated): https://pixabay.com/sound-effects/film-special-effects-applause-sound-effect-521104/
  - `murmur`: https://pixabay.com/sound-effects/people-crowd-murmuring-60721/
  - `explosion`: https://pixabay.com/sound-effects/film-special-effects-explosion-with-rubble-debris-1-413786/
  - `crumble*`: https://pixabay.com/sound-effects/film-special-effects-hit-rock-02-266304/
  - `breakdown`: https://pixabay.com/sound-effects/film-special-effects-robot-power-off-97246/
  - `clang`: https://pixabay.com/sound-effects/film-special-effects-deep-metal-clang-87901/
  - `fall*`: "Heavy Object Falling" by Universfield, https://pixabay.com/sound-effects/film-special-effects-heavy-object-falling-291096/
  - `hit*`: https://pixabay.com/sound-effects/film-special-effects-bullet-hit-metal-84818/
  - `servo*`: https://pixabay.com/sound-effects/technology-servo-1-panera-34143/ with the footstep below
  - `step*`: https://pixabay.com/sound-effects/film-special-effects-footstep-372877/
  - `power`: https://pixabay.com/sound-effects/power-outage-451574/
- `blade_*`: made for this game (synthesised, no recordings).
- `eyes*`, `awake`: supplied by the game's owner (ElevenLabs), cut from two recordings.
- `part*`, `scrap*`: supplied by the game's owner, cut from four recordings.
- `shell*` (shotgun), `brass*` (pistol), `clink*` (submachine gun): supplied by the game's owner, cut from ten recordings.
- `../audio/slowmo_in.mp3`, `../audio/slowmo_out.mp3`: supplied by the game's owner, shortened.
- `music_*`: supplied by the game's owner ("Symmetric Progression", "Corporate Decay", "Corporate Decay (1)", "Marble Lobby",
  "Trapped in the Loop" = chase, "Conveyor-Belt Combat" = horde, "The Final Gear" = boss, "Spiraling Detunings" = spiral, "Glassy Drone" = call, "Cold Green Lit" = server,
  "The Untrustworthy Core" = core, "Human-Machine Alliance" = ally (not used yet), "Sunny Morning Relief" = good (good ending), "Polite Descent" = bad (bad ending), "Factory Hall March (1)" = march, "Factory Hall March" = awake,
  "Final Machine Assault" = master, "Final Machine Assault (1)" = loose, "Cooling Metal" = cooling, "Cooling Metal (1)" = embers, "Auditorium Unease" = hallcalm, "Marble Reflections" = lobbycalm, "The Concierge's Waltz" = hotel,
  "Velvet Gloves and Iron Teeth" = chandelier, "The Weight of a Storm" = climb, "Thunderstorm Scale" = storm, "The Music Box Melody" = dawn, "Dangerous Groove" = pool, "Tiled Room Takedown" = party, "Hypnotic Combat Loop" = staff, "Icebreakers" = cutoff, "Vault Door Opens" = knows, "Tactical Lockdown" = guard, "One More Round" = round1, "One More Round1" = round2),
  cut to loops with `tools/music_loop.py`. The loop points are `LOOPS` in `src/audio.js`.
