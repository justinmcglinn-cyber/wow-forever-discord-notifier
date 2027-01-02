# ForeverNotify

**World of Warcraft: Forever → Discord.** An add-on plus a small Windows app that posts your deaths, level-ups, PvP fights and kills, a gold summary when you log out, and (for leaders) dungeon runs and raid nights with bosses, loot and a group photo, to your guild's Discord channels as they happen.

It's built for guilds where everyone runs it: each player's events land in the shared channels, setting up posts nothing to them, and the app updates itself.

**[Download ForeverNotify.exe](https://github.com/justinmcglinn-cyber/wow-forever-discord-notifier/releases/latest/download/ForeverNotify.exe)** · [All releases](https://github.com/justinmcglinn-cyber/wow-forever-discord-notifier/releases)

## Quick start (joining a guild that already uses it)

Have your guild's **team code** ready: it's in the pinned message of your guild's members-only Discord channel.

1. Download **[ForeverNotify.exe](https://github.com/justinmcglinn-cyber/wow-forever-discord-notifier/releases/latest/download/ForeverNotify.exe)** (direct link: https://github.com/justinmcglinn-cyber/wow-forever-discord-notifier/releases/latest/download/ForeverNotify.exe).
2. Run it. If Windows SmartScreen says it protected your PC (the app isn't code-signed), click **More info**, then **Run anyway**.
3. When it asks, paste the team code (copy it with the copy button on the code block in Discord; right-click pastes into the window). There's nothing else to answer.

It then does the rest by itself: installs itself in `%LOCALAPPDATA%\ForeverNotify` (with a Start menu shortcut; you can delete the downloaded file), finds your WoW Forever folder, installs the add-on, checks with Discord that every channel works (quietly: nothing is posted, and it only says something if a channel doesn't work) and turns on **start with Windows**. It finishes with a short summary (`All set:` with the channels, WoW folder, add-on and start with Windows), tucks its window into the ForeverNotify icon by the clock and keeps watching. If WoW Forever was already running, it tells you to type `/reload` in game.

To change anything later, click the ForeverNotify icon by the clock to show its window, press **Space**, then **C** (Discord channels, e.g. a new team code), **W** (WoW Forever folder), **A** (start with Windows on/off) or **P** (pause or resume posting). If it can't find your WoW folder by itself, it asks.

Already running ForeverNotify? Don't download it again: it updates itself, closes older copies and moves them to the Recycle Bin. Using your own Discord channels instead? See [Your own channels](#your-own-channels).


## What it posts

- 💀 **Deaths**: where you died, and who killed you (player or NPC) when known. Not posted inside raids and dungeons (the group leader's raid or dungeon post shows the wipes instead), battlegrounds or arenas
- ⬆️ **Level-ups**: new level, where you are, time played at the previous level (as in `/played`, so offline time doesn't count) and your character's total played time
- 🚨 **PvP alerts** ("is under attack"): your location (zone, subzone, coordinates, zone type), attacker name, level, race, class and guild, your health, and the number of hostile players nearby. World PvP only: not in battlegrounds or arenas
- 🗡️ **PvP kills**: each enemy-faction player *you* killed (in a group: your target when they died), with their level, class, race and guild when they were your target or had a nameplate, honor earned, your kill streak since your last death (from 2), two kills close together, and your health when it was low (a hot streak turns the post orange). Solo, every honorable kill is yours
- ⚔️ **Battle reports**: one post per group fight (after 30 s out of combat), titled by where it happened (`Battle of Tarren Mill – 5 enemies down in 1:35`), with your kills, the group's kills, honor and the enemies seen dying, instead of a post for every kill your group got. Posted by the group leader's ForeverNotify only, so a fight gets one report however many of you run it
- 💰 **Gold summary** when you log out: time online, net gold change, income and spending by source (loot, quests, vendor, AH, mail…), deaths, levels gained, and your gold on this character and across all your characters. A session where nothing happened (no gold, levels or deaths) isn't posted
- 🗝️ **Dungeon runs**, 🎯 **Solo runs** and 🏰 **Raid nights** (when you lead and choose to record): bosses, kill times and wipes, loot with item cards, the party and a group photo. See [Raid nights](#raid-nights)

Personal posts open with your class icon, name and level; dungeon runs, Solo runs and raid nights carry a picture banner across the top, and runs recorded with meters carry pictures of the bosses and everyone's damage or healing, DPS or HPS and score (a Solo run: its bosses and what you earned); the Gold summary carries a receipt picture. If a picture can't be made or sent, the post says it in words instead, so nothing is lost.

If Discord can't be reached (your internet drops, or Discord is down), posts wait and are sent once it's back, even after a restart. PvP alerts are dropped after 5 minutes (too late to help), everything else after a day.


## Your own channels

Not joining a guild with a team code? At the first question press **Enter** for the other options: one Discord channel for everything, or a separate channel per kind of message (deaths, level-ups, PvP alerts, PvP kills, gold summary).

For each channel: in Discord, **Server Settings → Integrations → Webhooks → New Webhook**, pick the channel, then **Copy Webhook URL**, and paste it when ForeverNotify asks. Keep these URLs private: anyone with one can post to that channel.

## Changing settings later

Press **Space** in the ForeverNotify window to open the shortcuts, then:

- **C**: choose the Discord channels again (a new team code, or your own webhooks). The new channels are checked quietly; only a channel that doesn't work is reported.
- **W**: choose the WoW Forever folder again (the add-on is installed there).
- **A**: start with Windows on or off.
- **P**: pause posting (deaths, Level-ups, PvP and Gold summaries) until you press it again (it then reads **Resume posting**) or restart ForeverNotify. Raid nights and dungeon runs you record still post.

Watching pauses for the question and carries on afterwards. The shortcuts are also open for 15 seconds when ForeverNotify starts; they close by themselves (or press **Esc**), so a stray key press does nothing.

More options (turning a kind of message off, an @mention on PvP alerts so your phone pings, a separate channel for PvP kills) are in `config.toml` in `%LOCALAPPDATA%\ForeverNotify`: open it in Notepad and restart ForeverNotify afterwards. Its `[webhooks]` section names each channel:

| Name | Messages |
|---|---|
| `default` | Any channel left empty below. Set only this for one channel for everything. |
| `deaths` | 💀 Deaths, with the killer when known |
| `level_ups` | ⬆️ Level-ups |
| `pvp_alerts` | 🚨 PvP alerts ("is under attack") |
| `pvp_kills` | 🗡️ Your PvP kills and group battle reports |
| `gold_summary` | 💰 Gold summary (after you log out) |
| `raid_nights` | 🏰 Raid nights (raid leaders; a Discord forum channel). Never uses `default` |
| `dungeons` | 🗝️ Dungeon runs and 🎯 Solo runs (a plain text channel). Never uses `default` |
| `leaderboard` | 🏆 Meters leaderboard (a read-only text channel; leaders write to it). Never uses `default` |

`[notify]` uses the same names (plus `test_messages`) to turn each kind off.

## The icon by the clock

While ForeverNotify runs, its icon sits by the clock (in the **^** overflow if Windows hides it; drag it out to keep it in view). It starts there, with no window and nothing on the taskbar, and only opens a window when you ask for it:

- **Click** the icon to open the window (everything ForeverNotify has logged so far); minimise it to put it back in the icon. Its X is greyed out so it can't be closed by accident: quit from the icon's menu.
- **Hover** over it to see what it's doing, one thing per line: its version, watching (or waiting for WoW Forever, or paused), posts today and the time of the last one, posts waiting to be retried, any that couldn't be posted, and a channel that stopped working. The window's title shows the same on one line (`ForeverNotify 1.2.1 · watching · 12 posts today · last post 21:14`).
- **Right-click** for the menu: the version at the top (greyed), **Show window** (what a click does), **Pause posting**, **Check channels** (asks Discord whether every channel still works and tells you in a notification), **Report a problem** (see [Troubleshooting](#troubleshooting)) and **Quit ForeverNotify**.
- **The icon itself** says how things are: the gold-rimmed FN shield when all is well, grey while posting is paused, and a red dot when a channel stopped working (hover for which).

**The window** shows one short line per thing that happened, with the time: `21:14   Posted: Ada Brightwood – died`, `From the game: /fnotify test`. A new day starts with a date line. Problems have a `!` after the time (in yellow, red for errors) and say what to do, e.g. `! The Deaths channel stopped working: Discord says its webhook was deleted. Get the current team code from your guild's Discord, then press Space, C.` After an update it says once `Updated to 1.2.2 (was 1.2.1).`. Pressing **Space** shows the shortcut bar (`[P] Pause posting  [C] Discord channels  [W] WoW folder  [A] Start with Windows: on  [Esc] Close`); it shows the current state, e.g. **Resume posting** while paused.


## Start with Windows and updates

ForeverNotify starts with Windows (for your user only; no admin rights), goes straight into its icon by the clock and waits quietly until WoW Forever is running. After you log out of the game it still posts the gold summary. Turn it off with **Space → A**, or in Windows' Settings → Apps → Startup.

It keeps itself up to date: at start-up, and every hour while WoW is closed, it checks this page for a newer release, checks the download against the SHA-256 published with the release, swaps it in and restarts, never in the middle of a run or a post. A new release reaches everyone about an hour after it's published. If the new version doesn't start, the previous one comes back by itself; once it has run well, the previous version and other leftovers are cleared off your PC. `check_for_updates = false` in `config.toml` turns this off.

Windows SmartScreen may warn that the app is unrecognised, because it isn't code-signed: click **More info → Run anyway**. Each release lists the SHA-256 of the exe; in PowerShell, `Get-FileHash .\ForeverNotify.exe` should print the same.

## Check it works

In game, type `/fnotify test`. Within a few seconds the ForeverNotify window shows the test arriving (`From the game: /fnotify test`) and checks every channel with Discord, the Raid nights and dungeons channels included, then says `Every Discord channel works.` or names the channel that doesn't. Nothing is posted to Discord.

Signals not arriving reliably on your PC? Type `/fnotify signaltest`: the add-on sends a few test signals with different square sizes and timings, and about 20 seconds later the ForeverNotify window lists which arrived and how to pick one with `/fnotify signal <px> <frames>` (`/fnotify signal default` goes back). Nothing is posted.

## In-game commands

| Command | Effect |
|---|---|
| `/fnotify` | Open the settings panel (also Esc > Options > AddOns > ForeverNotify); see [The settings panel](#the-settings-panel) |
| `/fnotify status` | A few lines in chat: what's posting and what isn't, whether you're recording (and if not, why), the last signal sent, the combat log and anything the game blocked |
| `/fnotify help` | Every command, grouped: posts on/off, leading, meter window, checks |
| `/fnotify test` | Check the whole path from the game to the ForeverNotify window, and every Discord channel (posts nothing) |
| `/fnotify death` / `level` / `pvp` / `kill` / `summary` | Turn Deaths, Level-ups, PvP alerts, PvP kills or the Gold summary on or off; chat answers e.g. `Level-ups on` |
| `/fnotify raid` / `photos` / `dungeons` | Turn Raid nights (on), Group photos (on) or Dungeon runs (on) on or off; see [Raid nights](#raid-nights) |
| `/fnotify solo` | Turn Solo runs (on) on or off: alone in a dungeon you're asked whether to record the run, and at the end whether to post it to the dungeons channel |
| `/fnotify photo` | Take the group photo now; `/fnotify photo skip` skips it (a dungeon run is still posted) |
| `/fnotify end` | End the dungeon run (group photo, then posted), solo run (posted as it is) or raid night now; for a group, also remember the boss you killed last as that instance's final boss (leader) |
| `/fnotify record` | Start recording this raid night or dungeon run after saying "Not this time" (raid or party leader, or on your own in a dungeon); if it can't, it says why |
| `/fnotify meters` | Turn meters on or off for the raid night or dungeon run you're recording (raid or party leader) |
| `/fnotify dps` | Show or hide the meter window (see [The meter window](#the-meter-window)). `/fnotify dps damage` / `healing` / `interrupts` and `fight` / `overall` / `run` set what it shows, `/fnotify dps rows 12` how many players (3 to 25), `/fnotify dps lock` stops moving and sizing, `/fnotify dps min` folds it to its title bar and opens it again, `/fnotify dps ask` brings back the question in dungeons, `/fnotify dps check` says what the game let it show in combat, `/fnotify dps clear` resets its stats (this fight and overall), `/fnotify dps reset` puts it back where and how it started |
| `/fnotify size` | Open the menu with the size slider for every ForeverNotify window in the game; `/fnotify size 120` sets the size (60 to 200%) |
| `/fnotify opacity` | The same menu, with the opacity slider; `/fnotify opacity 60` sets how solid the windows' backgrounds are (10 to 100%; text and bars stay readable) |
| `/fnotify skin` | How the windows look on this PC: `forever` (like the game's own windows), `press`, `metropolis`, `neon` or `classic` (also in the right-click menu). The change shows after you type `/reload` |
| `/fnotify ghost` | `off` or `on`: the race against your best run of this dungeon, in the meter and recording windows (on) |
| `/fnotify avatar` | your character's face on your own posts; stand still for about 35 seconds. Do it once on each character. `list` shows who has one, `remove` takes this one's away. When you log in on a character without one it asks if you want to make it; tick **Don't ask again** if you don't. `ask` turns that question on or off. Both are in the settings panel too |
| `/fnotify redline` | `off` or `on`: the bar with a mark at your own best, in a boss fight you've won before (on) |
| `/fnotify resets` | Whether the game said this dungeon was reset, and how many fresh ones you've had in the last hour |
| `/fnotify probe` | Check what the game allows for Raid nights and meters, and save the report |
| `/fnotify log` | Run every check at once. After a `/reload`, ForeverNotify saves them as one file in its `reports` folder |
| `/fnotify combatlog` | Turn combat-log reading on/off (off by default on Forever, which forbids it) |
| `/fnotify signaltest` | Send test signals with different square sizes and timings; the ForeverNotify window says which arrived (posts nothing) |
| `/fnotify signal <px> <frames>` | Set this PC's signal square (block size 2–12 pixels, hidden that many frames after the screenshot; `-1` = when saved); `/fnotify signal default` goes back |
| `/fnotify preview` | Show the signal grid for 5 seconds without taking a screenshot |
| `/fnotify look` | Preview the in-game Record question, the without-meters Recording window and the restyled meter window with made-up names and numbers (answers and sends nothing; run again to hide) |
| `/fnotify debug` | Debug lines in chat on or off |
| `/fnotify warehouse` | The Warehouse look for the posts this PC makes: `on`, `off`, or `guild` (follow the team code, the default); on its own it says which is set |

A mistyped command answers `No command "xyz". /fnotify help lists them.`

## The settings panel

`/fnotify` on its own (or Esc > Options > AddOns > ForeverNotify) opens a panel in the same look as the other windows (it follows your skin); Esc or its X closes it, and you can drag it. Every button does exactly what its `/fnotify` command does. Four tabs:

- **Notifications**: tick boxes in two columns, **Your posts** (Deaths, Level-ups, PvP alerts, PvP kills, Gold summary) and **When you lead a group** (Dungeon runs, Solo runs, Raid nights, Group photos), plus **Troubleshooting** (Combat log, Debug lines in chat) and **Avatar** (make one of this character, and whether you're asked at login). Click the box or its name. Under it, **Look**: **Window skin** says which skin your windows have and opens the menu to change it, and a Warehouse look button that steps through guild default, on and off. It changes only the posts your PC makes (your own posts, and runs or raid nights you lead), and your choice stays when you paste a new team code. The leaderboard always keeps the guild's look.
- **Leader tools**: a line at the top saying whether you're recording (or why it can't), then **This run** (Record, which reads **Recording** while you are; Record with meters, which becomes Turn meters on / off; End run now; Take group photo) and **Checks (post nothing)** (Test connection, Signal test, Probe).
- **Meter window**: show or hide it, what it measures, this fight, overall or this run, how many rows (5 to 25), lock it, whether to ask in dungeons, the size of all windows (a slider), reset its stats, reset its place and size, the in-combat check.
- **Status**: the same rows as `/fnotify status`.

Whether Discord got a post isn't shown in game (the add-on can't hear back): the ForeverNotify window and its icon by the clock show that.

## The meter window

`/fnotify dps` shows the dark Barlow-styled meter window with a bar per player from the game's own damage meter (it only reads it, never resets it). When you enter a dungeon or raid it asks whether you want it: **Show meter window** or **Not now**, and tick **Remember my choice** to have it open by itself from then on, or never be asked again (`/fnotify dps ask` asks again; `/fnotify dps ask always` / `never` sets it). Its header says what it shows and for how long (`Damage · this fight`, with a fight clock).

- **Recording with meters** (party dungeon, solo run or raid night): opens this one window by itself with a compact recording strip across the top (instance, elapsed time, bosses or mobs, wipes/deaths and **Stop**), starting on **this run** for dungeons and solo runs — no separate recording window opens, and you aren't asked again about showing the meter window (even if you chose never, which stays untouched). During a fight **this run** shows the live fight (marked `this run · live`), then switches back to the summed run once combat ends. Closing it (`×`) hides it for that run without stopping recording; when the run ends, the window returns to how it was before (open or closed, and its previous view). Recording **without meters** opens the small Recording window instead.
- **Click the title** to switch between damage, healing (with shields, after the fight) and interrupts. **Right-click** the window for its menu: what it shows, how many players, lock, minimise, **Reset stats** (this fight and overall start from zero; a run being recorded keeps its numbers), hide, and which fights: this fight, overall (kept across `/reload` and other add-ons' meter resets; starts fresh on login or `/fnotify dps clear`) or **this run** (every fight since you came into the dungeon or raid, for everyone in the group, leader or not; only you see it and nothing is posted. For the leader recording with meters it counts from there: the numbers the Discord post will use).
- **Move** it by dragging the title (or the recording strip). **Size** it by dragging its bottom right corner: wider, narrower, and as many rows as you like (3 to 25, it snaps to whole rows). **Everything bigger or smaller** (text and buttons too): the **Size** slider in the right-click menu, or Shift + drag the corner; it sets every ForeverNotify window, and they all have the menu. **Opacity** under it fades their backgrounds. It remembers all of it. `/fnotify dps lock` stops it being moved or sized by accident, `/fnotify dps reset` puts it back.
- **Minimise** it with the small button left of the close `×` (or `/fnotify dps min`): it folds down to its header (and recording strip when recording with meters) while the meter keeps counting, keeping its top edge where it is (and staying on screen when unfolded near the bottom). Click the button (or run `/fnotify dps min`) again to open it at the same size. Works even when locked, and is remembered across `/reload`, logging out and closing the window.
- **Race your own best run**: in a dungeon you've finished before, a line and a small track show how far ahead or behind your best run you are, boss by boss (the diamond is you, the upright mark your best run). Solo runs race solo runs, parties race parties. With the window closed, chat says it. Everyone gets it, not only the leader, and nothing is posted. `/fnotify ghost off` turns it off.
- **Race your best self**: in a fight with a boss you've killed before, a slim bar shows your damage or healing per second with a mark at your own best; everything past the mark turns gold. `/fnotify redline off` hides it.
- Each row has the player's place, name, total and per second, written the game's way (`48K`, `1.2M`). Your own row is marked with a left accent edge, a warm off-white name and a brighter track, and kept as the last row with your real place when you're further down; the mouse wheel scrolls to the rest. Out of combat, hover a bar for the details.
- **Leading a group**, the bottom line says whether this run counts: *Recording with meters: on the leaderboard*, *Recording without meters: not on the leaderboard*, or *Not recording*.
- **After a boss kill** it shows your DPS (or HPS if you healed more) against your own best on that boss, and the best it has seen there: `Rhahk'Zor: you 2000 DPS, new best (+12%) · best seen 2500 Shieldy`. Widen the window to read it all.

## Raid nights

For raid leaders (and dungeon leaders). Get the guild's raid team code from the members-only channel and paste it with **Space** then **C**; it adds the `raid_nights` channel (a Discord forum) and, if the guild uses one, the `dungeons` channel. Nobody else in the raid needs to do anything: only the raid leader's ForeverNotify posts, and if the leader doesn't run it nothing is posted that night. Nothing pings anyone.

**Recording is the leader's choice**: when you start leading a raid (or a dungeon party) inside the instance, a ForeverNotify window asks "Record this raid night?" (or "Record this run?"). **Record with meters** posts it with each player's damage, healing and a score (see **Meters** below), and **only runs recorded with meters count for the leaderboard**; **Without meters** posts it without them (`/fnotify meters` switches them later); **Not this time** posts nothing for that raid or run. **Stop** on the recording window asks first: post what there is, don't post it, or keep recording. Changed your mind? Type `/fnotify record` to start recording (with meters) after all (if it can't, it says why: not the leader, not inside, turned off…). A `/reload` keeps your answer, and a raid night that moves on to another raid carries on without asking again.

Using your own channels instead of a team code? Close ForeverNotify and, in a Command Prompt, run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe set-webhook raid_nights` (paste the forum channel's webhook when asked; it also starts the **Guild records** post) and `... set-webhook dungeons` for a dungeons text channel. Then start ForeverNotify again.

**What gets posted**: one forum post per night, named after the raid and the date (e.g. "Molten Core – Thu 11 Dec"), started at the first boss pull with a short "in progress" message (who's leading, how many in the raid). In it, as they happen:

- **Boss kills**: `Garr down in 4:08 · 2 wipes · first guild kill` (or `first try`, or `new guild record (was 2:30)` when a record falls), and a group photo
- **Wipes**: `Wipe on Garr after 2:50 · attempt 2 · 23% left`. The boss's health comes from the game's combat log, a file on the leader's PC: ForeverNotify turns it on while you record (with the game's option Advanced Combat Logging, which stays ticked) and off afterwards. `/combatlog` turns it off for that run. The files are in the game's `Logs` folder and get big on a raid night. ForeverNotify never deletes them, so delete old ones when you like
- **Loot** of epic quality or better, as an item card: the item's icon and a picture of its in-game tooltip (slot, stats, effects), its name linked to its Wowhead page, who won it and the other Need rolls
- `On to Onyxia's Lair after 10 bosses in Molten Core` when the night moves on to another raid

**The group photo** is optional: after each boss kill the raid leader is asked "Take a group photo?", with the boss's name. **Skip** (or no answer within a minute) takes none. **Count down** shows a band across the top of the screen, "Group photo in 10 / Face the boss. The UI hides for a moment.", with **Take now** (or type `/fnotify photo`) to take it straight away and **Skip** (or `/fnotify photo skip`) to cancel it; a dungeon run is still posted without it. The photo is taken with the whole UI hidden for a moment and uploaded to the night's post (very wide screenshots are trimmed to 16:9 so Discord shows them large). The UI can't be hidden in combat, so in combat the band says "Group photo after combat" and the photo waits for combat to end (and is skipped if that takes over a minute); it's never taken with the UI showing. `/fnotify photos` turns Group photos off altogether (and on again).

**End of the night**: when the raid's final boss dies, a "Raid complete" window asks the leader whether to post the night's summary. **Post summary** ends the night; **Not yet** carries on (you're asked again at the next final-boss kill). The night also ends after 10 minutes out of the group, or when you log out after leaving it. If you lose your connection or log out while still in the raid, it waits 30 minutes for you to come back and then carries on in the same post. The summary goes up a minute or two later, once the last loot has been handed out, at the top of the post (and a last line, `Night over: 10 bosses in 3h 5m`, points to it): the night's length, any first guild kills or new records, a **Bosses** list (each boss's best kill that night with its wipes and record mark, and bosses wiped on but never killed), then the loot by boss with the winning roll, and the meters. The shared **Guild records** post in the forum keeps the best time for each boss across all raid leaders, one table per raid, raids by tier and bosses in kill order.

**Solo runs** (on by default; `/fnotify solo` turns yours off): go into a dungeon on your own and you're asked "Record this run?". Say **Record** and your mobs, bosses, loot, gold, experience and your own damage meter count from there; you don't need to kill a boss. If you die, you're offered **Keep going** or **Cancel run**. When you teleport out, walk out, log back in or the instance is reset, you're asked whether it was a success: **Post it**, **Don't post**, or **Still going** if you're only popping out (time outside or logged out isn't counted). Posts look like `🎯 Sunken Temple – 143 mobs in 44:56`, or `🎯 The Deadmines – soloed in 24:31` when you kill the final boss, which posts by itself; `/fnotify end` posts a run as it is. Inviting someone to reset the instance for you doesn't affect the run; someone who fights alongside you is named in the post. When the game says the dungeon was reset (by you or someone in your group), the question and the recording strip say **fresh dungeon** next time you go in, and how many fresh ones you've had this hour (the game allows 5). Ticking **Also reset the dungeon when I post it** resets it as you post (all your dungeons, as the game's own reset does); it's off every time, so **Post it** alone never resets. An epic or better item you loot alone in a dungeon gets its own post with its item card (`🎯 Scarlet Monastery – epic drop`) even when you're not recording. No photo, and solo numbers stay off the leaderboard.

**Dungeon runs** (on by default; type `/fnotify dungeons` to turn them off): posted when you lead the party, say **Record** when asked, and your guild has a `dungeons` channel. Each run is one message a minute or two after the final boss dies (once its loot has been handed out, so it's in the post), or 10 minutes after you leave the dungeon (step out, for example to escape a wipe, and come back within 10 minutes: you're asked "Carry on with this run?" with **Carry on** and **New run**; Carry on, or pulling the next boss, keeps the same run, New run posts the run so far and starts a new one; going into a different dungeon ends it at once). The title says how it ended: `cleared in 45:00` (final boss down), `finished in 1:02:05` (ended by hand or on leaving) or `6/22 bosses in 55:04` (left before the final boss: the bosses killed out of the dungeon's, from a built-in list of every Forever dungeon's and raid's bosses). Then every rare or better item anyone got and who got it, best first (trash drops on the way to the first boss included; with the Need rolls for epic items; green items are counted), the bosses with their kill times and wipes (the final boss in bold), the party, and a group photo of the final boss. Epic and better drops (up to four) get an item card under the message, and every item name links to its Wowhead page. ForeverNotify knows how every Forever dungeon ends: its final boss, each wing's final boss, or, for Ragefire Chasm and the Stockade, all of their bosses (you're told in game when the final boss isn't known). Where it doesn't, type `/fnotify end` after the final boss: the group photo countdown starts, the run is posted, and that boss is remembered so the next run there finishes by itself.

**Meters**: **Record with meters** is the question's first button (`/fnotify meters` switches them on or off while recording), and only runs recorded with meters count for the leaderboard. After each boss your add-on reads the game's own damage meter, the same numbers its meter window shows (it's never reset, so your own meter keeps its numbers). The dungeon post then has two charts of the party: the **whole run** (everyone's total damage or healing, trash included, with their DPS or HPS), and the **boss kills** (a **score out of 100**, their DPS or HPS on the bosses and any deaths), with a crown for the top score; and up to three **Nice to know** lines, each `what: who, how much` (a new guild best, personal bests, the most improved, interrupts and dispels). In a raid **every boss attempt gets its own chart**, wipes too: each raider's total damage or healing and their DPS or HPS in that fight (score, deaths and personal bests after a kill). After a wipe the post also says how much of the boss was left (of each boss, when there are several); `about 23% left` means it was worked out from the damage, because the game didn't say. The night summary's chart adds up the night's boss kills; wipes don't count.

The score compares each player with the others in the same role that fight (damage dealers with damage dealers, healers with healers), plus surviving, weighted by role; interrupts and dispels only ever add to it, so having nothing to interrupt costs nobody points. A lone tank or healer is compared with their own best on that boss, or, before they have one, with the guild's best tank or healer there at about their level; when nobody has one yet, by the fight itself (a tank by how much of the damage they took for the group, a healer by how much of the group's damage they healed back). It's the guild's own number for that group on that boss, not a logs parse. Only the leader needs ForeverNotify for everyone to be included.

**Leaderboard**: if your guild has a `leaderboard` channel (officers: a read-only text channel; run `set-webhook leaderboard` with its webhook, which also posts the board, then share the new team code), it keeps the guild's best DPS and HPS on every raid and dungeon boss, in order (raids by tier, dungeons by level, bosses in kill order), with bests from the last 7 days marked *new*, and the recent personal bests, one line per player per day, updated by every leader after each run. Only guild members go on it (players from outside the guild still show in the run post). When it outgrows one message it adds another by itself, titled by what it covers (e.g. `Dungeon bests – levels 13–46`). Without it the scores still post, but there are no personal bests or guild bests.

**Before the first raid**: type `/fnotify probe` in a dungeon or raid (best after a boss fight with a loot roll) and share what it prints with your officers. It checks what the Forever client allows: encounter events, boss health, loot-roll chat lines, which boss is the final boss, hiding the UI for the photo, and what the game's built-in damage meter shows add-ons (for meters; run it right after a boss, out of combat).

**Rehearse before raid night**: close ForeverNotify and, in a Command Prompt, run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe rehearse-raid`. It posts a practice raid night ("ForeverNotify rehearsal") in your raid forum, checks every step (forum post, kill, wipe and loot lines, photo, summary, records table) and prints what worked, then deletes what it posted. The guild's real records aren't touched. Webhooks can't delete a whole forum post, so an admin deletes the leftover post. Add `--keep` to leave it up to look at.

**See how every post looks**: close ForeverNotify and run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe style-preview`. It posts a made-up example of each kind of post (deaths, Level-ups, PvP, the Gold summary, a dungeon run with and without meters, a Solo clear and a Solo run, a raid night's opening message, the leaderboard, both with a banner; `--theme warehouse` shows the guild's other look, `--skin press`, `metropolis`, `neon` or `forever` the pictures in another skin) to your channels, marked as a preview and pinging nobody, then deletes them when you press Enter. Add `--keep` to leave them up.

`/fnotify raid` turns Raid nights off for you (and on again).

## Keeping the team code inside the guild

For guild officers. The team code lets anyone who has it post into your guild's ForeverNotify channels (only post: a webhook can't read messages or reach other channels). ForeverNotify itself can't check who uses a code, so keep it inside the guild with Discord's permissions:

- Post it only in a channel locked to a guild role (a members-only channel), e.g. as a pinned message.
- When someone leaves on bad terms, or the code leaks: delete the webhooks in Discord (**Server Settings → Integrations → Webhooks**), which stops the old code at once; then whoever looks after ForeverNotify for the guild makes new ones and a new code, and posts it in the locked channel.
- Everyone's ForeverNotify then says the channel stopped working ("Discord says its webhook was deleted"), flashes its taskbar button, puts a red dot on its icon by the clock and shows a notification from it; they get the current code from the locked channel and paste it with **Space** then **C**.


## How it works

WoW add-ons can't access the internet, so this has two parts:

1. **The add-on**: when an event happens, the add-on draws a tiny coded colour square in the top-left corner, takes a screenshot and hides the square again a couple of frames later. The game's "Screen captured" message is muted for these (your own screenshots still show it).
2. **ForeverNotify.exe**: a small app on your PC. It watches the Screenshots folder, decodes the grid, posts a text message to your Discord webhook and deletes the signal screenshot. The gold summary is read from the add-on's saved data, which the game writes when you log out.

If ForeverNotify wasn't running when a signal was taken, it cleans up at its next start: deaths and level-ups from the last 10 minutes are still posted (marked "sent late (ForeverNotify wasn't running)"), and older signal screenshots are deleted unposted. Each of your own screenshots is read once and remembered in `screenshot_cache.json`, so later start-ups skip it.

The grid is drawn in physical screen pixels, so resolution, UI scale and window size don't matter: it decodes from 720p to 4K and ultrawide, and in windowed mode.

ForeverNotify only reads files the game writes. It never touches the game process and never sends keystrokes. Your own screenshots are never changed or uploaded (the only pictures it uploads from the game are taken by the add-on when someone asks for them: the raid or dungeon group photo, when the leader chooses **Count down**, and your character's face, if you choose to make an avatar).


## Privacy: what it sends and what it keeps

**What goes to Discord**, and only to the channels your guild set up (through the team code or your own webhooks):

- Your character's name, level and where you are (zone, area, coordinates) with each death, level-up and PvP alert.
- Who attacked or killed you, and the enemy players you killed (name, level, class, race, guild), as the game showed them.
- A small picture of your character's face, only if you made an avatar. It's your character in the game, never you.
- Time played per level, and after logout your gold for the session (earned and spent by source) and across your characters.
- If you lead a raid or dungeon run and choose to record it: the bosses, fight times and wipes, the loot and who won it (Need rolls for epic items), the party's names, classes and levels, and the group photo. With meters: each player's damage, healing, damage taken, interrupts, dispels and deaths per boss and over a dungeon run, and their score; the leaderboard keeps the guild's bests and each player's last kills per boss (a file attached to the board).

**Nothing else is sent anywhere.** There's no account, no analytics and nothing sent to the developer. Besides your guild's Discord webhooks, ForeverNotify only contacts GitHub, to check for and download updates, and, for a raid or dungeon leader's item cards, Wowhead's item tooltips (only the item's number is sent).

**What stays on your PC**, in `%LOCALAPPDATA%\ForeverNotify`: `config.toml` (your settings and the guild's webhook addresses), small state files so nothing is posted twice, `outbox.json`, the posts waiting while Discord can't be reached, and a log of what happened (`forevernotify.log`, and `signals.jsonl` with what the add-on sent). The log starts afresh as it grows (a few MB at most) and never holds webhook addresses or the team code. The add-on keeps its own saved data in your WoW folder like any add-on. Signal screenshots are deleted as soon as they're read, and a group photo is deleted once Discord has it. Your characters' faces are kept in the `avatars` folder until you type `/fnotify avatar remove`.

**Keep the team code and webhook addresses private.** Anyone who has them can post into your guild's channels, so never paste them in public places (including GitHub). If one leaks, see [Keeping the team code inside the guild](#keeping-the-team-code-inside-the-guild).


## Limits

- **Forever uses Midnight's add-on restrictions ("secret values").** The add-on checks every value before using it, so restricted values are skipped rather than causing errors. During boss encounters and Mythic+, some details (e.g. health) may be missing.
- **No combat log for add-ons on Forever.** The client forbids add-ons from reading the combat log in the game (trying shows a "blocked from an action only available to the Blizzard UI" popup), so the add-on leaves it off on clients with secret values. Attackers and killers are found from your target, focus, mouseover and nameplates instead: an enemy (player or NPC) has to be visible there and targeting you. For PvP alerts the player must also be able to attack you right now (so unflagged enemies in sanctuaries or neutral towns don't count), and players of your own faction are ignored (duels never alert). Keep enemy nameplates on for the best results. A stealthed attacker you never see shows up only once visible, and a death may say "Cause unknown" if the killer was never visible.
- **Blocked calls are reported.** If the game ever blocks the add-on, a red chat line names the function and `/fnotify status` (or the panel's Status tab) lists recent ones.
- **Kills come from the honorable-kill counter.** On Forever the combat log is blocked and the honor message doesn't name the victim ("You have been awarded 3 Honor."), so a kill is matched to an enemy player seen dying (your target or a nameplate). "Your kill" means they were your target when they died or in the 10 seconds before; killing blows can't be seen. In a group, kills you weren't targeting only appear in the battle report.
- **Time played per level comes from the server's `/played` count.** The add-on asks for it at login and /reload (the "Total time played" lines this would print in chat are hidden; a `/played` you type still shows). If the server doesn't answer, the add-on's own count is used, but only for a level it saw from the start, so the first level-up after installing it, or after levelling without it, may have no time.
- **The gold summary is posted about 30 seconds after logout.** The delay lets ForeverNotify tell a real logout from a `/reload`. If the game crashes, the session isn't saved and no summary is sent. If ForeverNotify wasn't running when you logged out, it posts that summary the next time it starts while WoW is closed (it remembers what it has posted in `state.json`, so nothing is sent twice).


## Troubleshooting

1. **Nothing in Discord?** Type `/fnotify test` in game. Within a few seconds the ForeverNotify window should log `From the game: /fnotify test`, then `Every Discord channel works.` or a line for any channel that doesn't. If the window shows nothing, check the add-on is enabled at character select and that ForeverNotify points at the right WoW Forever folder (press **Space** then **W** in the ForeverNotify window to choose it again).
2. **Some signals missing?** Type `/fnotify signaltest` (see [Check it works](#check-it-works)); `/fnotify signal 6 -1` brings back the larger, slower square of earlier versions.
3. **Something missing or odd?** Type `/fnotify status` and check its "Blocked by the game" line says nothing.
   **Pictures in posts causing trouble** (slow posts, a picture that looks wrong)? Add `pictures = false` under `[look]` in `%LOCALAPPDATA%\ForeverNotify\config.toml` (add the `[look]` line if it isn't there) and restart ForeverNotify: posts then go out with their words only.

4. **Reporting a problem:** type `/reload` in game (so the add-on's notes are included), then right-click the icon by the clock and choose **Report a problem**. It makes a zip with the log and opens its folder; send it to whoever looks after ForeverNotify in your guild. Nothing is sent by itself. It holds character names from your runs and alerts, but no webhook addresses, team code, gold or Windows user name.
