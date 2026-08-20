# PlayTime game data

Corrections that PlayTime cannot work out on its own, in one JSON file.

PlayTime finds games by walking folders and reading the `.exe` files it finds.
That works most of the time, and there are cases where it cannot work at all —
not because the rules need tuning, but because the answer isn't in the folder.
The one that started this file:

```
  ASN_App_PcDx9_Final.exe    8.8 MB   the game
  Launcher.exe              10.1 MB   what actually starts it
```

Both are real executables. The bigger one is the launcher. Nothing on disk says
which to run — but the person who installed it and watched it fail knows.
This is where that goes.

The app fetches `gamedata.json` from this repo once a day, keeps a copy so it
works offline, and ships with the version that was current at release.

## Adding something

Edit `gamedata.json`, open a pull request, say how you know. One entry per PR is
fine and preferred — small ones get merged faster.

```json
{
  "schema": 1,
  "updated": "2026-08-20",
  "junkExe": ["oalinst"],
  "entrypoint": {
    "asn_app_pcdx9_final.exe": "Launcher.exe"
  },
  "appidByExe": {
    "asn_app_pcdx9_final.exe": 212480
  },
  "notOnSteam": []
}
```

### `junkExe` — never the game

Lowercase fragments matched anywhere in an exe's filename. `"oalinst"` catches
`OALInst.exe`, the OpenAL installer that ships beside a lot of games.

Use these for **installers, redistributables, crash handlers and tools** — things
that are never the game, in any folder. Not for launchers: a launcher is often
exactly what should run.

Two characters minimum, and letters/digits/`.`/`_`/`+`/`-` only. It is a plain
substring, not a pattern — `.*` will be rejected rather than matched.

### `entrypoint` — run this instead

`"the exe PlayTime picks": "the exe that actually starts the game"`.

Keyed on the **wrong** pick because that name is distinctive. Keying it on
`launcher.exe` would apply to every game that ships one.

The value must be a **bare filename** — no `/`, no `\`, no `..`, no drive
letters. PlayTime only ever looks for that name among the files already in the
folder the user chose, and anything else is refused.

### `appidByExe` — the right Steam appid

`"exe filename": 212480`. Use it when PlayTime links a game to the wrong Steam
entry, which usually shows up as the wrong cover art or somebody else's
achievements.

Find the appid in the game's Steam store URL:
`store.steampowered.com/app/`**`212480`**`/Sonic_and_All_Stars_Racing_Transformed/`

A number Steam itself wrote for an installed game always wins over this file —
this is for everything Steam never installed.

### `notOnSteam` — stop guessing

Exe filenames for games that have no Steam page at all. Without this, PlayTime
searches by name and finds something that shares a few words: League of Legends
matched *CONVERGENCE: A League of Legends Story*, and inherited its art.

## Rules

- `schema` must be `1`. A file that fails validation is ignored **whole** — the
  app keeps its previous copy rather than half-trusting a broken one.
- Keys and filenames are compared lowercase.
- Nothing here identifies a person, a machine, or a library. Filenames and Steam
  appids only.
- No links to game downloads, keys, cracks or emulators. This file describes
  files people already have.
