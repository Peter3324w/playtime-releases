<p align="center">
  <img src="docs/logo.png" alt="PlayTime" width="96">
</p>

<h1 align="center">PlayTime</h1>

<p align="center">
  Tracks every hour you play across every launcher, then turns your sessions into stats, streaks and achievements.
</p>

<p align="center">
  <a href="https://peters-cave.vercel.app/apps/playtime/download"><b>Download for Windows</b></a>
  ·
  <a href="https://github.com/Peter3324w/playtime-releases/releases">All releases</a>
  ·
  <a href="https://peters-cave.vercel.app/apps/playtime">Website</a>
  ·
  <a href="https://peters-cave.vercel.app/feedback?app=playtime">Feedback</a>
</p>

![PlayTime](docs/screens/playtime.png)

This is the public home of PlayTime: the installers, the release notes, the
game data file the app reads, and the long version of everything the website
says in a sentence.

## Contents

- [Download](#download)
- [Installing](#installing)
- [What PlayTime does](#what-playtime-does)
- [Free and Pro](#free-and-pro)
- [Adding your games](#adding-your-games)
- [Updates](#updates)
- [Your data](#your-data)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Game data](#game-data)
- [Feedback](#feedback)

## Download

| File | For |
| --- | --- |
| `Playtime-Setup-<version>-x64.exe` | Almost every PC. Pick this one if you are not sure. |
| `Playtime-Setup-<version>-ia32.exe` | Older 32-bit Windows only. |

The newest version is always on the
[Releases page](https://github.com/Peter3324w/playtime-releases/releases/latest),
and [this link](https://peters-cave.vercel.app/apps/playtime/download) always
starts the 64-bit download of the newest one.

**Needs:** Windows 10 or 11. An internet connection
is only needed for cover art, Discover, friends, updates and Pro; tracking works
offline.

To check which Windows you have: **Settings → System → About → System type**.
"64-bit operating system" means the x64 installer.

## Installing

1. Run the installer you downloaded.
2. If Windows shows **"Windows protected your PC"**, click **More info**, then
   **Run anyway**. Windows shows this for any app that is new and not yet
   widely downloaded; it is not a virus warning.
3. Choose where to install, or keep the default, and finish.
4. PlayTime opens on an empty library. Add your games (see
   [Adding your games](#adding-your-games)) and you are done.

PlayTime starts with Windows and sits in the tray, so it can count a game you
launch from anywhere. Closing the window does not stop tracking; quit from the
tray icon if you want it fully closed. Starting with Windows can be turned off
from the tray icon's menu.

To uninstall: **Settings → Apps → Installed apps → PlayTime → Uninstall**. Your
library stays in `%APPDATA%\playtime\` in case you come back; delete that
folder too if you want it gone.

## What PlayTime does

<table>
  <tr>
    <td width="33%"><img src="docs/screens/home.webp" alt="Home"></td>
    <td width="33%"><img src="docs/screens/library.webp" alt="Library"></td>
    <td width="33%"><img src="docs/screens/stats.webp" alt="Stats"></td>
  </tr>
  <tr>
    <td align="center">Home</td>
    <td align="center">Library</td>
    <td align="center">Stats</td>
  </tr>
</table>

- **Automatic tracking.** PlayTime notices when a game is running and counts
  the time. Launch it from Steam, Epic, a desktop shortcut or the folder; it
  does not matter. There is no overlay and nothing to press.
- **Steam import.** Reads your Steam library and brings your existing hours
  with it, so your history does not start at zero.
- **Scan a folder.** Point it at a folder of games and it adds them all,
  skipping installers, redistributables and tools.
- **Covers, automatically.** Cover art and banners from Steam and SteamGridDB,
  or your own image.
- **Achievements.** Read from the game's local save files and filled in with
  names, icons and rarity. No API key needed.
- **Collections.** Group the library into folders; a game can be in as many as
  you like.
- **Streaks and milestones.** A daily streak, and a note when a game crosses an
  hour worth marking.
- **Stats and Insights.** Weekly trends, per-game breakdowns, when you play and
  what kind of player that makes you.
- **Journal.** Your sessions as a diary, with room for notes.
- **Recap.** Your week, month and year told back to you, with share cards for
  your most played and top game.
- **Discover.** Find your next game from Steam's public data.
- **Friends and leaderboards.** Add friends by code, see what they are playing,
  and rank on hours or streaks.
- **Six themes.** Midnight, Graphite, Deep, Moss, Rose and Light.
- **Crash-safe.** Every save is written whole with a backup beside it, so a
  crash or power cut cannot break your library.
- **Google Drive backup.** Optional copy of your library in a hidden folder in
  your own Drive.

## Free and Pro

Tracking is free forever. Pro adds the parts that read your hours back to you.

| | Free | Pro |
| --- | :---: | :---: |
| Automatic tracking, unlimited games | Yes | Yes |
| Library, collections, covers | Yes | Yes |
| Achievements | Yes | Yes |
| Steam import and folder scan | Yes | Yes |
| Discover | Yes | Yes |
| Friends and leaderboards | Yes | Yes |
| Stats, Insights and play patterns | | Yes |
| Milestones | | Yes |
| Journal | | Yes |
| Recap | | Yes |
| Recap share cards without the PlayTime watermark | | Yes |

- **Pay what you want, from $1.** Pick an amount, pay once, and Pro is yours.
  Paying more does not unlock anything extra; it goes toward a better PC to
  build PlayTime on.
- **One payment.** No subscription, no renewals, nothing to cancel, and every
  future update is included.
- **30-day trial.** Every new install unlocks the Pro pages for 30 days so you
  can see them work first.
- **Refunds.** Any amount, in full, within 30 days.
- **Gift Pro.** Buy Pro for a friend and send them a code.

Buy from the **Pro** page inside the app, or on the
[website](https://peters-cave.vercel.app/apps/playtime/buy).

## Adding your games

There are three ways in, and you can mix them:

- **Import from Steam.** One click. Titles, Steam app ids and your past hours
  come across exactly.
- **Scan a folder.** Point PlayTime at a folder like `D:\Games`. It finds the
  games inside, skips installers and tools, and splits collections into their
  separate games.
- **Add one .exe.** For a single game, pick its `.exe` by hand.

Games from Epic, GOG, Xbox, itch.io and elsewhere come in by folder. Those
launchers do not share your past playtime, so their hours start the day you
add them.

If PlayTime picks the wrong `.exe` for a game, open the game's **⋯** menu and
use **Check directory** to choose the right one.

## Updates

PlayTime checks for a new version when it starts and shows a banner when one
is out. Click it to download the new installer, then run it over your current
install; your library, settings and Pro stay as they are. The newest installer
is also always on the
[Releases page](https://github.com/Peter3324w/playtime-releases/releases/latest).

What changed in each version is in its
[release notes](https://github.com/Peter3324w/playtime-releases/releases).

## Your data

- **Your library lives on your PC**, in `%APPDATA%\playtime\`. Every session is
  saved the moment it ends.
- **No account is needed.** Tracking, the library, achievements and Discover
  all work without one.
- **An account** (email and password, or Google) is only for friends,
  leaderboards and Pro. Your friends see your display name, what you are
  playing and the totals leaderboards rank on.
- **Google Drive backup is opt-in.** It writes to a hidden app folder in your
  own Drive and nowhere else.
- **No ads and no selling your data.**

## FAQ

**Does it slow my games down?**
No. It checks which programs are running every five seconds and does nothing
else while you play. There is no overlay hooked into the game.

**Does it work offline?**
Yes. Tracking and your library work with no connection. Covers, Discover,
friends and updates wait until you are back online.

**Will I lose my hours if my PC crashes?**
No. Each save is written in one piece with a backup kept beside it, so the
worst a crash can do is lose the session that was running.

**I reinstalled Windows. How do I get my library back?**
Copy the `%APPDATA%\playtime\` folder to the new install before opening
PlayTime, or restore it from Google Drive backup if you turned it on.

**Does it track games that are not on Steam?**
Yes. Anything with an `.exe` can be tracked: add it by folder or by hand.

**Is Pro a subscription?**
No. One payment, yours forever, with every future update included.

**I bought Pro on another PC. How do I get it here?**
Sign in with the same account. Pro belongs to your account, not the PC.

**Is there a Mac or Linux version?**
Not yet. PlayTime is Windows only for now.

## Troubleshooting

**A game is not being tracked.**
Make sure the game is in your library and PlayTime is running (look for the
tray icon). If the game starts through a separate launcher `.exe`, use
**Check directory** in the game's **⋯** menu to pick the one that actually
runs the game.

**A game has the wrong cover or the wrong achievements.**
It was matched to the wrong Steam entry. Change the cover from the game's
**⋯** menu. If it is wrong for everyone, it can be fixed for all users in the
[game data](#game-data).

**Windows says the installer is not safe.**
See step 2 of [Installing](#installing).

**Pro did not unlock after paying.**
Make sure you are signed in with the account you paid with, then restart
PlayTime. If it is still locked, send [feedback](#feedback) with the email you
paid with.

**Something else.**
Send [feedback](#feedback) and say what you did, what you expected and what
happened instead. A screenshot helps.

## Game data

`gamedata.json` in this repo holds fixes PlayTime cannot work out by itself:
which `.exe` actually starts a game, which Steam entry a game really is, and
which files are never a game. The app downloads it once a day and keeps a copy
for offline use.

Anyone can add a fix. How the file works is in [GAMEDATA.md](GAMEDATA.md), and
the rules for pull requests are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Feedback

Bugs, ideas and questions go through the
[feedback page](https://peters-cave.vercel.app/feedback?app=playtime).

## Licence

PlayTime is proprietary: copyright (c) 2026 Peter Phiri, all rights reserved.
Download and use it freely; copying, renaming or redistributing it is not
allowed. `gamedata.json` is the exception and is public domain (CC0). Details
are in [LICENSE](LICENSE).
