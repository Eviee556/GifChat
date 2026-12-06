# GifChat

Animated GIFs in World of Warcraft chat, with one shared GIF library that everyone stays in sync with.
Made for WoW Forever; the addon also lists the main game.

`gifs/` is the library. `GifChat.zip` is the addon, with the same GIFs already converted for WoW.

![How to use GifChat: install it once with Install Auto-Update.bat, where the AddOns and GifChat folders are, the /gif commands, optional macros, and how to suggest a GIF by email. The same steps are written out below.](docs/how-to-use.png)

## The GIFs

Type the command under a GIF to send it, or pick one with `/gif options`.

<!-- gifs:start -->
<table>
<tr><td align="center"><img src="gifs/2025.gif" height="120" alt="2025 GIF"><br><code>/gif 2025</code></td><td align="center"><img src="gifs/Axe.gif" height="120" alt="axe GIF"><br><code>/gif axe</code></td><td align="center"><img src="gifs/Bang.gif" height="120" alt="bang GIF"><br><code>/gif bang</code></td><td align="center"><img src="gifs/Cat_Laugh.gif" height="120" alt="catlaugh GIF"><br><code>/gif catlaugh</code></td></tr>
<tr><td align="center"><img src="gifs/CatWizard.gif" height="120" alt="catwizard GIF"><br><code>/gif catwizard</code></td><td align="center"><img src="gifs/ChainSawDance.gif" height="120" alt="chainsawdance GIF"><br><code>/gif chainsawdance</code></td><td align="center"><img src="gifs/Dance01.gif" height="120" alt="dance01 GIF"><br><code>/gif dance01</code></td><td align="center"><img src="gifs/Dance02.gif" height="120" alt="dance02 GIF"><br><code>/gif dance02</code></td></tr>
<tr><td align="center"><img src="gifs/Destroyed.gif" height="120" alt="destroyed GIF"><br><code>/gif destroyed</code></td><td align="center"><img src="gifs/EDPShock.gif" height="120" alt="edpshock GIF"><br><code>/gif edpshock</code></td><td align="center"><img src="gifs/Femboy.gif" height="120" alt="femboy GIF"><br><code>/gif femboy</code></td><td align="center"><img src="gifs/FemboyDance.gif" height="120" alt="femboydance GIF"><br><code>/gif femboydance</code></td></tr>
<tr><td align="center"><img src="gifs/Femboyo.gif" height="120" alt="femboyo GIF"><br><code>/gif femboyo</code></td><td align="center"><img src="gifs/GothMommy.gif" height="120" alt="gothmommy GIF"><br><code>/gif gothmommy</code></td><td align="center"><img src="gifs/KitKnight.gif" height="120" alt="kitknight GIF"><br><code>/gif kitknight</code></td><td align="center"><img src="gifs/Leaked.gif" height="120" alt="leaked GIF"><br><code>/gif leaked</code></td></tr>
<tr><td align="center"><img src="gifs/leo_tree.gif" height="120" alt="leotree GIF"><br><code>/gif leotree</code></td><td align="center"><img src="gifs/lmao.gif" height="120" alt="lmao GIF"><br><code>/gif lmao</code></td><td align="center"><img src="gifs/meow.gif" height="120" alt="meow GIF"><br><code>/gif meow</code></td><td align="center"><img src="gifs/MeowedOn.gif" height="120" alt="meowedon GIF"><br><code>/gif meowedon</code></td></tr>
<tr><td align="center"><img src="gifs/mrow.gif" height="120" alt="mrow GIF"><br><code>/gif mrow</code></td><td align="center"><img src="gifs/Noted.gif" height="120" alt="noted GIF"><br><code>/gif noted</code></td><td align="center"><img src="gifs/Oofie.gif" height="120" alt="oofie GIF"><br><code>/gif oofie</code></td><td align="center"><img src="gifs/PDF.gif" height="120" alt="pdf GIF"><br><code>/gif pdf</code></td></tr>
<tr><td align="center"><img src="gifs/Sigh.gif" height="120" alt="sigh GIF"><br><code>/gif sigh</code></td><td align="center"><img src="gifs/Spidey.gif" height="120" alt="spidey GIF"><br><code>/gif spidey</code></td><td align="center"><img src="gifs/SquareUp.gif" height="120" alt="squareup GIF"><br><code>/gif squareup</code></td><td align="center"><img src="gifs/Tongue.gif" height="120" alt="tongue GIF"><br><code>/gif tongue</code></td></tr>
</table>
<!-- gifs:end -->

## Suggest a GIF

Want a GIF added? Email **[evieegamearts@gmail.com](mailto:evieegamearts@gmail.com?subject=GifChat%20GIF%20suggestion)** with:

- the GIF, or a link to it
- the name people should type, such as `lol` for `/gif lol` (letters and numbers only)
- who made it, and whether you have permission to share it

The library is public, so please only suggest GIFs you made or have permission to share. Not every suggestion will be added.

## The two folders

| Folder | What it's for |
|---|---|
| `F:\Games\World of Warcraft\_forever_\Interface\AddOns` | **WoW's AddOns folder.** Every addon goes in here, each in its own folder. |
| `F:\Games\World of Warcraft\_forever_\Interface\AddOns\GifChat` | **The GifChat addon.** Updates go here, and the converted GIFs land in its `Gifs` folder. |

`F:\Games` is an example. Use wherever your WoW is installed; the part from `World of Warcraft\` onwards stays the same.
For the main game, use `_retail_` instead of `_forever_`.

**Don't put `.gif` files straight into `AddOns\GifChat`.** WoW can't read `.gif` files, and the next update removes anything
that isn't part of the addon. Want a GIF added? See [Suggest a GIF](#suggest-a-gif).

## Install with auto-update (Windows)

1. Download **[GifChat-Installer.zip](https://github.com/Eviee556/GifChat/releases/latest/download/GifChat-Installer.zip)**, then **extract the whole zip**.
2. Double-click **Install Auto-Update.bat**. It finds WoW, shows which folders it will use, and asks before changing anything.
   If Windows warns you, the scripts are plain text: open `updater\update.ps1` from the extracted zip and read it first, then choose *More info > Run anyway*.
3. Restart WoW and type `/gif options`.

WoW addons can't download anything themselves, so a hidden Windows task checks this repo every 30 minutes while you're
signed in. When something changed, it replaces `AddOns\GifChat` with the new version. **Restart WoW to see new GIFs.**

- It adds one scheduled task and writes to `AddOns\GifChat` (creating the AddOns folder if needed), `%LOCALAPPDATA%\GifChat`
  and a temporary download folder it deletes afterwards. It doesn't touch the game, your addon settings or other addons.
- It doesn't update itself. If the updater changes, download the newest installer and run it again.
- It installs whatever is on this repo's `main` branch, so only use it if you trust the people who can change this repo.
- The last result is in `%LOCALAPPDATA%\GifChat\last-check.txt`.
- **To turn it off:** double-click **Stop Auto-Update.bat** (in the zip). The addon stays installed.
- Moved WoW? Run **Install Auto-Update.bat** again.

**Without auto-update:** download **[GifChat.zip](https://github.com/Eviee556/GifChat/raw/main/GifChat.zip)**, extract it,
copy its `GifChat` folder (the one with `GifChat.toc` in it) into your AddOns folder and restart WoW.
It should end up as `AddOns\GifChat\GifChat.toc`. This link always has the newest GIFs. Download it again to update.

## Commands

| Command | What it does |
|---|---|
| `/gif` | Lists every GIF |
| `/gif meow` | Sends a GIF to guild chat |
| `/gif meow party` | Sends it to `guild`, `officer`, `say`, `yell`, `party`, `raid` or `instance` |
| `/gif options` | Opens the GIF picker. Left-click a GIF to send it to your chat box's current channel |
| `/gif settings` | Size, seconds on screen, and turning GIFs or the small chat pictures on or off |
| `/gif fav meow` | Marks a favourite with `*`, or removes it. This doesn't keep a GIF that is removed from the library |
| `/gif reset` | Puts the GIF back beside the chat at normal size |

There's a 5 second wait between GIFs. On a playing GIF: drag to move, mouse wheel to resize, right-click to close.

**Macros (optional):** make a macro with `/gif catlaugh` in it and put it on your action bar to send that GIF with one click.

Players need the addon to see GIFs in game. Everyone else sees a link.

## Discord

`/gif` sends a link to the GIF, usually the copy in this library. Discord can show `.gif`
links as moving GIFs. Pictures show as stills, and videos may only show as a link.
To mirror guild chat, use Blizzard's own link between your guild and Discord, in the game's Social options.
Addon users also see the GIF in game if someone in Discord pastes the same link or types `[gif:meow]`.
Links only work for GIFs that have been shared here.

In game, GIFs play at up to 128 px and 32 frames, without sound. Videos are cut to 4 seconds.

## License

Created by **Charlize Pauli**. **Copyright (c) 2026 Charlize Pauli. All rights reserved.**

You can download, install and use GifChat for free. Without written permission, you can't re-upload it, share changed
versions, use its code in another project or sell it. See the [license](LICENSE) for the details.

**The GIFs aren't covered by this license.** They belong to their creators. If one is yours and you want it removed,
email [evieegamearts@gmail.com](mailto:evieegamearts@gmail.com?subject=GifChat%20GIF%20removal).
