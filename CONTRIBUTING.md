# Contributing

## Before you open a PR

**Your change is public domain.** `gamedata.json` is released under CC0 (see
[LICENSE](LICENSE)); opening a pull request means you agree to release your
entry the same way.

**Say how you know.** "Launcher.exe is the one that works, the other opens and
closes instantly" is a good reason. "I think it's this one" is not — a wrong
entry sends every PlayTime user's game to the wrong executable.

**One game per pull request.** A PR that fixes one thing can be merged in a
minute. A PR that fixes nine has to be verified nine times.

**Bump `updated`** to the date you are editing, `YYYY-MM-DD`.

## Checking your JSON

```
python3 -m json.tool gamedata.json > /dev/null && echo ok
```

A trailing comma is the usual mistake, and it invalidates the whole file for
everyone until it is fixed.

## What gets rejected automatically

The app validates this file before using any of it. These are silently dropped,
so they will not error — they just won't work:

| | Why |
| --- | --- |
| `"entrypoint"` value with `/`, `\` or `..` | It chooses what gets executed. Bare filenames only. |
| `"junkExe"` entry under two characters | `"x"` would match half a library. |
| `"junkExe"` entry with `.` `*` `\|` `(` `)` | Matched as literal text, never as a pattern. |
| An appid ≤ 0 or absurdly large | Not a Steam appid. |
| A file over 512 KB, or over 5000 entries | If it gets that big it needs a different shape. |

## Things this file cannot fix

- **A game that isn't detected at all.** That's a scan problem — open an issue on
  the app instead, with the folder layout.
- **Wrong cover art with the right appid.** That's the art picker's job; change
  it in the app under a game's ⋯ menu.
- **Your own library.** Everything here ships to everyone. A one-off fix belongs
  in the app's "Check directory" screen.
