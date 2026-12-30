# ShelfSort

**Your Steam library, finally sorted.**

ShelfSort is a Windows app that organizes your Steam library into real Steam collections in one click. It sorts every game by series, genre, play status or your own rules, then syncs the result straight into the Steam client.

### [Download ShelfSort for Windows](https://github.com/AlonelyCat31/ShelfSort/releases/latest)

Enjoying it? [Buy me a coffee](https://buymeacoffee.com/alonelycat31) or [donate with PayPal](https://www.paypal.com/paypalme/gamehubbot).

![ShelfSort dashboard](assets/dashboard.png)

## Why ShelfSort

Big Steam libraries get messy fast. Hundreds of games, no order, and sorting them by hand takes hours. ShelfSort does it for you in seconds, and you stay in control of how.

## Features

- **One-click sort.** Press *Sort my library* and every game lands in exactly one collection. No duplicates, no clutter.
- **You set the order.** Choose what wins when a game fits more than one group: Playing, Series, Retro, Genre, Backlog and more. Drag them into the order you like.
- **Series detection.** Games from the same franchise (LEGO, Resident Evil, Batman and many more) are grouped together automatically.
- **Custom groups.** Make your own collections like *Retro*, *Detective* or *Co-op* with simple rules, or start from a ready-made preset.
- **Backlog tracking.** See what you have never played, what you are playing now and what is worth going back to.
- **Library view.** Fast search, filters, notes and per-game status, with drag and drop onto collections.
- **Statistics** and **"what to play next"** suggestions, all computed on your PC.
- **Templates.** Start from a ready-made setup (by genre, by series, Steam Deck, social and more) and share your own setup as a file.
- **Extra collections.** Optional Steam Deck Verified / Playable, Short games, Multiplayer, Co-op, Couch co-op and Controller support collections.
- **Undo last sync** in one click.

### More than sorting

- **Play Next.** Can't decide? A picker chooses from your backlog, with filters for installed, short, co-op, Deck Verified and how long a game takes to beat.
- **Playtime goals** like "finish 2 games this month", tracked from your Steam playtime.
- **Achievements.** Your completion across every game, what's almost done and the easiest achievements left.
- **Year in review and library card.** Shareable images of your year in games and your library.
- **Wishlist and sales.** Your wishlist with live prices, discounts and release dates.
- **Play with Friends.** Multiplayer games you and your Steam friends both own.
- **Storage.** Big installed games you haven't played in months, so you can free up space.
- **Quick launcher.** Press Ctrl+Alt+S anywhere, type a game and press Enter to play.
- **Theme Shop.** 17 free themes. Shape themes turn your library into a bookshelf, game cases, cartridges, polaroids, vinyl or holo cards. Colour themes change the look.
- **Soundtracks.** Search any Steam game and play its soundtrack from Spotify or YouTube inside the app. With Spotify Premium, play the full album in your Spotify app.

![Choosing the sort order](assets/sort-priority.png)

## Safe by design

- **Preview first.** You see every change before anything is written.
- **Backup always.** Your Steam collections are backed up before every sync, and any backup can be restored in one click.
- **Password never.** ShelfSort never asks for your Steam password. It works with the files Steam already keeps on your PC.
- **Your collections stay yours.** Collections you made yourself in Steam are never deleted, and you can protect any collection so ShelfSort never touches it.

![Your library](assets/library.png)

## Install

1. Download `ShelfSort-Setup-1.2.0.exe` from the [latest release](https://github.com/AlonelyCat31/ShelfSort/releases/latest).
2. Run it and follow the installer.
3. Windows will likely show "Windows protected your PC". This is Windows SmartScreen, and it appears because the installer is not code-signed (a paid certificate), not because anything is wrong with it. Click **More info**, then **Run anyway**.

**Requirements:** Windows 10 or 11 (64-bit) with Steam installed and signed in at least once.

## How syncing works

Steam keeps collections in memory while it runs, so ShelfSort closes Steam briefly to save your changes:

1. Review the preview of what will change.
2. ShelfSort closes Steam normally. Your games and downloads are not affected.
3. ShelfSort backs up your collections, writes the new ones and checks them.
4. Steam starts again and your new collections are there, synced to Steam Cloud.

### Steam updates

Steam saves collections in a format that Valve does not publicly document. If a Steam update changes it, syncing could stop working until ShelfSort is updated. Nothing would be lost, since ShelfSort backs up your collections before every change, and I'll keep ShelfSort updated to follow Steam's changes.

## Optional: Steam Web API key

ShelfSort finds the games on your PC automatically. To include every game you own, even ones you have never installed, you can add a free Steam Web API key in Settings. Get one at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey). The key is stored encrypted on your PC and is only sent to Steam.

## Support

Found a bug or have an idea? [Open an issue](https://github.com/AlonelyCat31/ShelfSort/issues).

## Support the project

If ShelfSort saved you some time, you can support its development:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/alonelycat31)
[![PayPal](https://img.shields.io/badge/PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/gamehubbot)

Thank you!

## Credits and legal

ShelfSort builds on research and code from [Steam Library Organizer](https://github.com/okabeeer/SteamLibraryOrganizer) by okabeeer, released under the MIT License. See [LICENSE](LICENSE).

ShelfSort is not affiliated with, endorsed by or sponsored by Valve Corporation. Steam and the Steam logo are trademarks and/or registered trademarks of Valve Corporation in the U.S. and/or other countries.
