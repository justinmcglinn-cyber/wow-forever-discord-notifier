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

To change anything later, click the ForeverNotify icon by the clock to show its window, press **Space**, then **C** (Discord channels, e.g. a new team code), **W** (WoW Forever folder), **A** (start with Windows on/off) or **P** (pause posting). If it can't find your WoW folder by itself, it asks.

Already running ForeverNotify? Don't download it again: it updates itself, and nothing changes for you. Using your own Discord channels instead? See [Your own channels](#your-own-channels).


## What it posts

- 💀 **Death**: where you died, and who killed you (player or NPC) when known. Not posted inside raids and dungeons (the group leader's raid or dungeon post shows the wipes instead), battlegrounds or arenas
- ⬆️ **Level up**: new level, location, time played at the previous level (as in `/played`, so offline time doesn't count)
- ⚔️ **PvP attack**: your location (zone, subzone, coordinates, zone type), attacker name, level, race, class and guild, your health, and the number of hostile players nearby. World PvP only: not in battlegrounds or arenas
- 🗡️ **PvP kill**: each enemy-faction player *you* killed (in a group: your target when they died), with their level, class, race and guild when they were your target or had a nameplate, honor earned and your kill streak since your last death (a hot streak turns the post orange). Solo, every honorable kill is yours
- ⚔️ **Battle report**: one post per group fight (after 30 s out of combat) with your kills, the group's kills, honor, fight length and the enemies seen dying, instead of a post for every kill your group got. Posted by the group leader's ForeverNotify only, so a fight gets one report however many of you run it
- 💰 **Logout gold summary**: session length, net gold change and gold/hour, income and spending by source (loot, quests, vendor, AH, mail…), deaths, levels gained, and total gold across all your characters
- 🗝️ **Dungeon runs** and 🏰 **raid nights** (when you lead and choose to record): bosses, kill times and wipes, loot with item cards, the party and a group photo. See [Raid nights](#raid-nights)

If Discord can't be reached (your internet drops, or Discord is down), posts wait and are sent once it's back, even after a restart. PvP alerts are dropped after 5 minutes (too late to help), everything else after a day.


## Your own channels

Not joining a guild with a team code? At the first question press **Enter** for the other options: one Discord channel for everything, or a separate channel per kind of message (deaths, level-ups, PvP alerts, PvP kills, gold summary).

For each channel: in Discord, **Server Settings → Integrations → Webhooks → New Webhook**, pick the channel, then **Copy Webhook URL**, and paste it when ForeverNotify asks. Keep these URLs private: anyone with one can post to that channel.

## Changing settings later

Press **Space** in the ForeverNotify window to open the shortcuts, then:

- **C**: choose the Discord channels again (a new team code, or your own webhooks). The new channels are checked quietly; only a channel that doesn't work is reported.
- **W**: choose the WoW Forever folder again (the add-on is installed there).
- **A**: start with Windows on or off.
- **P**: pause posting (deaths, level-ups, PvP and gold summaries) until you press it again or restart ForeverNotify. Raid nights and dungeon runs you record still post.

Watching pauses for the question and carries on afterwards. The shortcuts are also open for 15 seconds when ForeverNotify starts; they close by themselves (or press **Esc**), so a stray key press does nothing.

More options (turning a kind of message off, an @mention on PvP alerts so your phone pings, separate channels for PvP kills or the PvP flag) are in `config.toml` in `%LOCALAPPDATA%\ForeverNotify`: open it in Notepad and restart ForeverNotify afterwards. Its `[webhooks]` section names each channel:

| Name | Messages |
|---|---|
| `default` | Any channel left empty below. Set only this for one channel for everything. |
| `deaths` | 💀 Deaths, with the killer when known |
| `level_ups` | ⬆️ Level-ups |
| `pvp_alerts` | ⚔️ "Under attack" alerts |
| `pvp_kills` | 🗡️ Your PvP kills and group battle reports |
| `gold_summary` | 💰 Gold summary after logout |
| `pvp_flag` | PvP flag on/off (only with `/fnotify flag` in game); empty = `pvp_alerts` |
| `raid_nights` | 🏰 Raid-night feed (raid leaders; a Discord forum channel). Never uses `default` |
| `dungeons` | Dungeon runs (a plain text channel). Never uses `default` |
| `leaderboard` | 🏆 Meters leaderboard (a read-only text channel; leaders write to it). Never uses `default` |

`[notify]` uses the same names (plus `test_messages`) to turn each kind off.

## The icon by the clock

While ForeverNotify runs, its icon sits by the clock (in the **^** overflow if Windows hides it; drag it out to keep it in view). It starts there, with no window and nothing on the taskbar, and only opens a window when you ask for it:

- **Click** the icon to open the window (everything ForeverNotify has logged so far); minimise it to put it back in the icon. Its X is greyed out so it can't be closed by accident: quit from the icon's menu.
- **Hover** over it to see what it's doing: watching (or waiting for WoW Forever), posts today, the time of the last one, posts waiting to be retried and any that failed. The window's title shows the same.
- **Right-click** for **Pause posting**, **Show window**, **Check channels** (asks Discord whether every channel still works and tells you in a notification) and **Quit**.


## Start with Windows and updates

ForeverNotify starts with Windows (for your user only; no admin rights), goes straight into its icon by the clock and waits quietly until WoW Forever is running. After you log out of the game it still posts the gold summary. Turn it off with **Space → A**, or in Windows' Settings → Apps → Startup.

It keeps itself up to date: at start-up, and every 6 hours while WoW is closed, it checks this page for a newer release, checks the download against the SHA-256 published with the release, swaps it in and restarts. If anything goes wrong the current version keeps running. `check_for_updates = false` in `config.toml` turns this off.

Windows SmartScreen may warn that the app is unrecognised, because it isn't code-signed: click **More info → Run anyway**. Each release lists the SHA-256 of the exe; in PowerShell, `Get-FileHash .\ForeverNotify.exe` should print the same.

## Check it works

In game, type `/fnotify test`. Within a few seconds the ForeverNotify window shows the test arriving (`Signal TEST`) and checks every channel with Discord, the raid-night and dungeon channels included. Nothing is posted to Discord: the window only says something if a channel doesn't work.

Signals not arriving reliably on your PC? Type `/fnotify signaltest`: the add-on sends a few test signals with different square sizes and timings, and about 20 seconds later the ForeverNotify window lists which arrived and how to pick one with `/fnotify signal <px> <frames>` (`/fnotify signal default` goes back). Nothing is posted.

## In-game commands

| Command | Effect |
|---|---|
| `/fnotify` | Open the settings panel (also Esc > Options > AddOns > ForeverNotify): notifications on/off, leader tools, the meter window and status, one click for every command below |
| `/fnotify status` | Show status and which notifications are on, in chat |
| `/fnotify test` | Check the whole path from the game to the ForeverNotify window, and every Discord channel (posts nothing) |
| `/fnotify death` / `level` / `pvp` / `kill` / `summary` / `flag` | Toggle that notification (`flag` = PvP flag on/off, off by default) |
| `/fnotify raid` / `photos` / `dungeons` | Toggle the raid-night feed (on), the boss-kill photo question (on) or dungeon runs (on); see [Raid nights](#raid-nights) |
| `/fnotify solo` | Toggle solo clears (on): a dungeon you clear on your own, near your level, is posted to the dungeons channel |
| `/fnotify photo` | Take the boss-kill group photo now |
| `/fnotify end` | End the dungeon run (group photo, then posted) or raid night now, and remember the last boss you killed as that instance's final boss (leader) |
| `/fnotify record` | Start recording this raid night or dungeon run after saying "Not this time" (raid or party leader) |
| `/fnotify meters` | Turn meters on or off for the raid night or dungeon run you're recording (raid or party leader) |
| `/fnotify dps` | Show or hide the meter window: a bar per player with their total and per second (click the title: damage, healing, avoidable damage, interrupts; right-click: this fight or overall; drag to move). `/fnotify dps check` says what the game let it show in combat, `/fnotify dps reset` moves it back |
| `/fnotify probe` | Check what the game allows for the raid-night feed and save the report |
| `/fnotify combatlog` | Turn combat-log reading on/off (off by default on Forever, which forbids it) |
| `/fnotify signaltest` | Send test signals with different square sizes and timings; the ForeverNotify window says which arrived (posts nothing) |
| `/fnotify signal <px> <frames>` | Set this PC's signal square (block size 2–12 pixels, hidden that many frames after the screenshot; `-1` = when saved); `/fnotify signal default` goes back |
| `/fnotify preview` | Show the signal grid for 5 seconds without taking a screenshot |
| `/fnotify debug` | Toggle debug output in chat |

## Raid nights

For raid leaders (and dungeon leaders). Get the guild's raid team code from the members-only channel and paste it with **Space** then **C**; it adds the `raid_nights` channel (a Discord forum) and, if the guild uses one, the `dungeons` channel. Nobody else in the raid needs to do anything: only the raid leader's ForeverNotify posts, and if the leader doesn't run it there's no feed that night. Nothing pings anyone.

**Recording is the leader's choice**: when you start leading a raid (or a dungeon party) inside the instance, a popup asks "post this raid night to your guild's Discord?". **Record** posts it; **Record with meters** posts it with each player's numbers and score (see **Meters** below); **Not this time** posts nothing for that raid or run. Changed your mind? Type `/fnotify record` to start recording after all. A `/reload` keeps your answer, and a raid night that moves on to another raid carries on without asking again.

Using your own channels instead of a team code? Close ForeverNotify and, in a Command Prompt, run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe set-webhook raid_nights` (paste the forum channel's webhook when asked; it also starts the **Guild records** post) and `... set-webhook dungeons` for a dungeons text channel. Then start ForeverNotify again.

**What gets posted**: one forum post per night, named after the raid and the date (e.g. "Molten Core – Thu 11 Dec"), started at the first boss pull. In it, as they happen:

- **Boss kills**: fight time, the attempt number that night, "first guild kill" when the boss isn't in the guild records yet, and a group photo
- **Wipes**: how far into the fight, and the boss's health when the game allows it
- **Loot** of epic quality or better, as an item card: the item's icon and a picture of its in-game tooltip (slot, stats, effects), its name linked to its Wowhead page, who won it and the other Need rolls

**The group photo** is optional: after each boss kill the raid leader is asked "Take a group photo?". **Skip** (or no answer within a minute) takes none. **Count down** starts a 10-second countdown, "Group photo in 10 – face the boss", so the raid can turn to the boss; click **Take now** (or type `/fnotify photo`) to take it straight away. The photo is taken with the whole UI hidden for a moment and uploaded to the night's post. The UI can't be hidden in combat, so in combat the photo waits for combat to end (and is skipped if that takes over a minute); it's never taken with the UI showing. `/fnotify photos` turns the photo question off altogether (and on again).

**End of the night**: when the raid's final boss dies, the leader is asked "Raid complete – post the night's summary?". **Post summary** ends the night; **Not yet** carries on (you're asked again at the next final-boss kill). The night also ends after 10 minutes out of the group, or at logout. The summary goes up a minute or two later, once the last loot has been handed out, at the top of the post: the full loot list with rolls, and each boss's kill time, marked when it sets or beats the guild record. The shared **Guild records** post in the forum keeps the best time for each boss across all raid leaders.

**Solo clears** (on by default; `/fnotify solo` turns yours off): clear a dungeon on your own and it's posted to the dungeons channel, with your level against the dungeon's, the bosses and their times, your loot and one line from your own damage meter. Nothing to answer: alone in a dungeon it records by itself, and only a finished run is posted (its last boss, or `/fnotify end`). Only when you're at most 5 levels above the dungeon's top level, so farming runs stay quiet. Group up partway and the solo run is dropped. No photo, and solo numbers stay off the leaderboard.

**Dungeon runs** (on by default; type `/fnotify dungeons` to turn them off): posted when you lead the party, say **Record** when asked, and your guild has a `dungeons` channel. Each run is one message a minute or two after the last boss dies (once its loot has been handed out, so it's in the post), or 10 minutes after you leave the dungeon (step out, for example to escape a wipe, and come back within 10 minutes: you're asked **Carry on** or **New run**; Carry on, or pulling the next boss, keeps the same run, New run posts the run so far and starts a new one; going into a different dungeon ends it at once): run time, bosses with their kill times and wipes (the final boss crowned), every rare or better item anyone got and who got it (trash drops on the way to the first boss included) (with the Need rolls for epic items; green items are counted), the party, and a group photo of the final boss. The best drops (up to four, rare or better) get an item card under the message, and every item name links to its Wowhead page. ForeverNotify knows how every Forever dungeon ends: its final boss, each wing's final boss, or, for Ragefire Chasm and the Stockade, all of their bosses (except Blackmaw Hold, not yet published; you're told in game when the last boss isn't known). Where it doesn't, or gets it wrong, type `/fnotify end` after the last boss: the group photo countdown starts, the run is posted, and that boss is remembered so the next run there finishes by itself.

**Meters**: choose **Record with meters** (or type `/fnotify meters`) and after each boss your add-on reads the game's own damage meter, the same numbers its meter window shows (it's never reset, so your own meter keeps its numbers). The dungeon post then lists each player with a **score out of 100**, their total damage or healing over the whole run (trash included), any avoidable damage they took (standing in fire and the like) and any deaths, grouped by role, with a 👑 for the top score, the top boss DPS (the score counts boss fights, the total counts trash too) and up to three more **Nice to know** lines (a new guild best, personal bests, the biggest improvement, who stood in the fire, interrupts and dispels, a clean run). Raid kills get a short line with the top damage and healing; the night summary gets a Meters section (with avoidable damage too).

The score compares each player with the others in the same role that fight (damage dealers with damage dealers, healers with healers), plus surviving and avoiding avoidable damage, weighted by role; interrupts and dispels only ever add to it, so having nothing to interrupt costs nobody points. A lone tank or healer is compared with their own best on that boss, or, before they have one, with the guild's best tank or healer there at about their level; only when nobody has one yet does their score show `—`. It's the guild's own number for that group on that boss, not a logs parse. Only the leader needs ForeverNotify for everyone to be included.

**Leaderboard**: if your guild has a `leaderboard` channel (officers: a read-only text channel; run `set-webhook leaderboard` with its webhook, which also posts the board, then share the new team code), it keeps the guild's best damage and healing per second on every raid and dungeon boss, in order (raids by tier, dungeons by level, bosses in the order you kill them), and the latest personal bests, updated by every leader after each run. Only guild members go on it (players from outside the guild still show in the run post). When it outgrows one message it adds another by itself. Without it the scores still post, but there are no personal bests or guild bests.

**Before the first raid**: type `/fnotify probe` in a dungeon or raid (best after a boss fight with a loot roll) and share what it prints with your officers. It checks what the Forever client allows: encounter events, boss health, loot-roll chat lines, which boss is last, hiding the UI for the photo, and what the game's built-in damage meter shows add-ons (for a coming meters feature; run it right after a boss, out of combat).

**Rehearse before raid night**: close ForeverNotify and, in a Command Prompt, run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe rehearse-raid`. It posts a practice raid night ("ForeverNotify rehearsal") in your raid forum, checks every step (forum post, kill, wipe and loot lines, photo, summary, records table) and prints what worked, then deletes what it posted. The guild's real records aren't touched. Webhooks can't delete a whole forum post, so an admin deletes the leftover post. Add `--keep` to leave it up to look at.

**See how every post looks**: close ForeverNotify and run `%LOCALAPPDATA%\ForeverNotify\ForeverNotify.exe style-preview`. It posts a made-up example of each kind of post (deaths, level-ups, PvP, gold summary, dungeon run with and without meters, the leaderboard) to your channels, marked as a preview and pinging nobody, then deletes them when you press Enter. Add `--keep` to leave them up.

`/fnotify raid` turns the whole feed off for you (and on again).

## Keeping the team code inside the guild

For guild officers. The team code lets anyone who has it post into your guild's ForeverNotify channels (only post: a webhook can't read messages or reach other channels). ForeverNotify itself can't check who uses a code, so keep it inside the guild with Discord's permissions:

- Post it only in a channel locked to a guild role (a members-only channel), e.g. as a pinned message.
- When someone leaves on bad terms, or the code leaks: delete the webhooks in Discord (**Server Settings → Integrations → Webhooks**), which stops the old code at once; then whoever looks after ForeverNotify for the guild makes new ones and a new code, and posts it in the locked channel.
- Everyone's ForeverNotify then says Discord no longer has that channel, flashes its taskbar button and shows a notification from its icon; they get the new code from the locked channel and paste it with **Space** then **C**.


## How it works

WoW add-ons can't access the internet, so this has two parts:

1. **The add-on**: when an event happens, the add-on draws a tiny coded colour square in the top-left corner, takes a screenshot and hides the square again a couple of frames later. The game's "Screen captured" message is muted for these (your own screenshots still show it).
2. **ForeverNotify.exe**: a small app on your PC. It watches the Screenshots folder, decodes the grid, posts a text message to your Discord webhook and deletes the signal screenshot. The gold summary is read from the add-on's saved data, which the game writes when you log out.

If ForeverNotify wasn't running when a signal was taken, it cleans up at its next start: deaths and level-ups from the last 10 minutes are still posted (marked "sent late"), and older signal screenshots are deleted unposted. Each of your own screenshots is read once and remembered in `screenshot_cache.json`, so later start-ups skip it.

The grid is drawn in physical screen pixels, so resolution, UI scale and window size don't matter: it decodes from 720p to 4K and ultrawide, and in windowed mode.

ForeverNotify only reads files the game writes. It never touches the game process and never sends keystrokes. Your own screenshots are never changed or uploaded (the only picture it uploads is the raid or dungeon group photo, taken by the add-on when the leader chooses **Count down**).


## Privacy: what it sends and what it keeps

**What goes to Discord**, and only to the channels your guild set up (through the team code or your own webhooks):

- Your character's name, level and where you are (zone, area, coordinates) with each death, level-up and PvP alert.
- Who attacked or killed you, and the enemy players you killed (name, level, class, race, guild), as the game showed them.
- Time played per level, and after logout your gold for the session (earned and spent by source) and across your characters.
- If you lead a raid or dungeon run and choose to record it: the bosses, fight times and wipes, the loot and who won it (Need rolls for epic items), the party's names, classes and levels, and the group photo. With meters: each player's damage, healing, damage taken, interrupts, dispels and deaths per boss and over a dungeon run, and their score; the leaderboard keeps the guild's bests and each player's last kills per boss (a file attached to the board).

**Nothing else is sent anywhere.** There's no account, no analytics and nothing sent to the developer. Besides your guild's Discord webhooks, ForeverNotify only contacts GitHub, to check for and download updates, and, for a raid or dungeon leader's item cards, Wowhead's item tooltips (only the item's number is sent).

**What stays on your PC**, in `%LOCALAPPDATA%\ForeverNotify`: `config.toml` (your settings and the guild's webhook addresses) small state files so nothing is posted twice, and `outbox.json`, the posts waiting while Discord can't be reached. The add-on keeps its own saved data in your WoW folder like any add-on. Signal screenshots are deleted as soon as they're read, and a group photo is deleted once Discord has it.

**Keep the team code and webhook addresses private.** Anyone who has them can post into your guild's channels, so never paste them in public places (including GitHub). If one leaks, see [Keeping the team code inside the guild](#keeping-the-team-code-inside-the-guild).


## Limits

- **Forever uses Midnight's add-on restrictions ("secret values").** The add-on checks every value before using it, so restricted values are skipped rather than causing errors. During boss encounters and Mythic+, some details (e.g. health) may be missing.
- **No combat log on Forever.** The client forbids add-ons from reading the combat log (trying shows a "blocked from an action only available to the Blizzard UI" popup), so the add-on leaves it off on clients with secret values. Attackers and killers are found from your target, focus, mouseover and nameplates instead: an enemy (player or NPC) has to be visible there and targeting you. For PvP alerts the player must also be able to attack you right now (so unflagged enemies in sanctuaries or neutral towns don't count), and players of your own faction are ignored (duels never alert). Keep enemy nameplates on for the best results. A stealthed attacker you never see shows up only once visible, and a death may say "Cause unknown" if the killer was never visible.
- **Blocked calls are reported.** If the game ever blocks the add-on, a red chat line names the function and `/fnotify status` (or the panel's Status tab) lists recent ones.
- **Kills come from the honorable-kill counter.** On Forever the combat log is blocked and the honor message doesn't name the victim ("You have been awarded 3 Honor."), so a kill is matched to an enemy player seen dying (your target or a nameplate). "Your kill" means they were your target when they died or in the 10 seconds before; killing blows can't be seen. In a group, kills you weren't targeting only appear in the battle report.
- **Time played per level comes from the server's `/played` count.** The add-on asks for it at login and /reload (the "Total time played" lines this would print in chat are hidden; a `/played` you type still shows). If the server doesn't answer, the add-on's own count is used, but only for a level it saw from the start, so the first level-up after installing it, or after levelling without it, may have no time.
- **The gold summary is posted about 30 seconds after logout.** The delay lets ForeverNotify tell a real logout from a `/reload`. If the game crashes, the session isn't saved and no summary is sent. If ForeverNotify wasn't running when you logged out, it posts that summary the next time it starts while WoW is closed (it remembers what it has posted in `state.json`, so nothing is sent twice).


## Troubleshooting

1. **Nothing in Discord?** Type `/fnotify test` in game. Within a few seconds the ForeverNotify window should log `Signal TEST`, plus a line for any channel that doesn't work. If the window shows nothing, check the add-on is enabled at character select and that ForeverNotify points at the right WoW Forever folder (press **Space** then **W** in the ForeverNotify window to choose it again).
2. **Some signals missing?** Type `/fnotify signaltest` (see [Check it works](#check-it-works)); `/fnotify signal 6 -1` brings back the larger, slower square of earlier versions.
3. **Something missing or odd?** Type `/fnotify status` and check no "Blocked by the game" lines are listed.
4. **Reporting a problem:** turn on `/fnotify debug`, run ForeverNotify with `ForeverNotify.exe -v run`, reproduce it, and share what the window printed.
