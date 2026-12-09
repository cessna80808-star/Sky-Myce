# Sky-Myce changelog

Newest first. Every release gets a `## <version> (<date>)` section with one line per change you can see in game. The
Daily Digest shows this whole file, the update prompt shows the section for the new version, and a copy goes to Discord.

## 2.9.1 (2026-12-09)
- Closing the in-game browser before a page finishes opening no longer crashes the game.

## 2.9.0 (2026-11-26)
- Sky-Myce now runs on Minecraft 26.2 only. 2.8.0-beta-061 is the last build for 26.1.2.
- The Spirit Leap menu no longer shows live previews, and Crush Camera is gone for now. Both need a camera that doesn't work on 26.2 yet.

## 2.8.0-beta-061 (2026-11-24)
- The Dungeon Tracker HUD can show a time frame instead of your total: this session, today, this week, this month or this year. Open chat and click the HUD to switch, or pick one in the Dungeon Tracker settings.

## 2.8.0-beta-060 (2026-11-24)
- New Blood timer, on by default: counts down to 20 seconds after Blood opens in server time, so it stops while the server lags. Choose how many seconds it counts (3 by default) in Dungeon Routing settings, and move it in the HUD editor.
- The Dungeon Tracker HUD is cleaned up, and its coins per hour is fixed. It showed 0/h because chests opened at Croesus were left out of the rate.
- Auto Recombobulators and Master Skull Tier 5 no longer count as rare drops.

## 2.8.0-beta-059 (2026-11-24)
- The RNG Journal is redesigned. Trends now has stat cards, a drops chart, drops by item with icons and rarity colors, a rarity bar and a table of recent runs, and History is tidier.
- Price History works on essence.
- New `/m7pb party` command (also `/sm m7pb party`) that shows the M7 S+ PB of everyone in your party. M7 PB lookups no longer post a "Looking up" message or "(selected profile)".

## 2.8.0-beta-058 (2026-11-23)
- The Hide Repeated Lines setting for NPC Dialogue has a shorter, clearer description.

## 2.8.0-beta-057 (2026-11-23)
- The Average run card in Dungeon Splits only shows the number of runs for All time; Last 10 and the other windows just show their name.

## 2.8.0-beta-056 (2026-11-23)
- NPC Dialogue has a new Hide Repeated Lines option, on by default. Each of Mort's lines at the start of a dungeon now opens the dialogue box only the first time, and other NPC lines have a small [Hide] button after them in chat that keeps that line out of the box from then on. [Show] on the line brings it back.

## 2.8.0-beta-055 (2026-11-23)
- The Dungeon Splits pace now follows your recent runs more closely: for each split still to come it leaves out the best and worst of your last 10 times and counts newer runs more than older ones, so pace adjusts within a few runs when you switch parties.

## 2.8.0-beta-054 (2026-11-22)
- `!ai` in party chat now works as a short form of `!allinvite`, toggling the party's All Invite setting when you are the leader.

## 2.8.0-beta-053 (2026-11-22)
- The Dungeon Splits HUD now shows your pace next to your PB instead of Best possible: your splits so far in this run, plus your average over your last 10 runs for each split still to come. The separate Pace Timer setting is gone, since pace is always shown there now.

## 2.8.0-beta-052 (2026-11-22)
- Sky-Myce now also runs on Minecraft 26.2. It is a separate jar from the 26.1.2 one, and each updates from its own channel: a 26.2 install only gets 26.2 builds, and a 26.1.2 install keeps getting 26.1.2 builds. Nothing changes if you stay on 26.1.2.
- On 26.2, the live player views in the Leap menu (Leap POV) and the Crush Camera are not available yet and show as unavailable. Everything else works the same as on 26.1.2.
- Minecraft 26.2 uses Vulkan graphics by default. With Vulkan, Sky-Myce draws its menus with its simpler fallback renderer, because the normal one needs OpenGL. Menus still work; switching graphics back to OpenGL in Video Settings brings the normal renderer back.

## 2.8.0-beta-051 (2026-11-10)
- Fixed: when a party member types !coords, !fps, !tps or !ping, your answer now always goes to party chat. Before, it went to whichever chat channel you had selected, so with All chat or guild chat selected your coordinates, FPS, TPS or ping were posted there.
- Fixed: !kick, !transfer, !promote and !demote now only act on a party member whose name matches exactly, or on the one member whose name starts with what was typed. Before, any member whose name just contained the typed letters could be picked, so !kick a could kick the first member with an "a" in their name.
- Safe Kismet Reroll now protects you even when the chest profit overlay is turned off; before, it did nothing without telling you. It also blocks a reroll when one of the rewards has no known price yet, instead of treating that reward as worth nothing, and it says why in chat when it blocks one. Holding CTRL still rerolls anyway.
- Stash Helper now leaves items with an unknown price alone instead of marking them as worthless and blocking you from picking them up. Item values use the Bazaar and Auction price types you chose in the dungeon tracker settings.
- Global Chat: a message with several lines (these come from Discord) now shows as one chat entry, with " | " between the lines. Before, each extra line started a new chat row without the Global Chat prefix, so it could look like a different kind of message.
- Fixed: if one saved Daily Digest entry was no longer valid after an update (for example an item the mod no longer recognises), the whole saved digest was reset: daily tasks, recent drops and the news cache. Now only that entry is dropped and the rest is kept.
- Connecting Discord: the page that asks you to confirm which Minecraft account you are connecting can no longer be skipped. You continue with a button on that page, and a link that jumps straight past it no longer works. Nothing changes in how you start connecting from the mod.
- The mod now only sends your community session to the official Sky-Myce service. If you had pointed the relay address at a different server, that server no longer receives it, so online features will not work through it.
- Leaderboards: if you open them too quickly, you are now told you are being rate limited instead of seeing "community unavailable".
- Discord bot: typing in the account unlink suggestions no longer uses up your command limit.
- Player Guide: the guide now describes Party IRC (/sm party, or /sm pc), Minecraft-only chat with party members who also run Sky-Myce. The old note saying it was unavailable is gone.

## 2.8.0-beta-050 (2026-11-05)
- Pickobulus Commission Spot is now called Pickobulus Helper. While you hold a tool with Pickobulus, it shows exactly which blocks a blast would break at the block you are aiming at (up to 20 blocks away) and how many. The calculation comes from Skyblocker's Pickobulus helper. It works in the Dwarven Mines, Glacite Tunnels and Great Glacite Lake, Crystal Hollows, Mineshafts, Gold Mines and Deep Caverns, and no longer needs an open commission.
- The marker for the best spot for your open block commissions stays, with its arrow and the Pickobulus Direction widget, but it now picks the spot with that same exact calculation, so its block count is exact instead of an estimate.
- The Pickobulus Radius setting is gone; it is no longer needed.
- The helper only shows while Pickobulus is off cooldown. It reads the Pickaxe Ability line in the tab list and falls back on the chat messages if that line is turned off.
- Fixed: XP Per Hour and Pickobulus Direction could not be placed in the HUD editor until they had something to show. They now show an example there when their feature is on.
- Fixed: XP Per Hour now always shows a HOTM XP line on mining islands (a dash until the first reward), and claimed commissions are recognised more reliably.

## 2.8.0-beta-049 (2026-11-04)
- Wool Gemstones: gemstone panes keep their thin pane shape and just use the wool texture instead of being drawn as full blocks. Glass blocks are still full wool.
- Pickobulus Commission Spot only runs while you hold a tool with the Pickobulus ability selected.
- New Pickobulus Direction widget: when the spot is off screen, behind you or anywhere you aren't looking, it shows an arrow toward it, how many blocks a blast would break and how far away it is.
- The Pickobulus marker looks better: the outline glides to a new spot and gently pulses, and the blocks ripple in from the centre with a soft wave. Both follow the Animations setting.
- New Pickobulus Color setting changes the colour of the marker, blocks, arrow and label. Settings now have a colour picker for this.
- New XP Per Hour widget (under General, off by default): estimated HOTM XP and Skill XP per hour over the last 10 minutes. HOTM XP counts rewards shown in chat and commissions you claim.
- Updating no longer keeps old copies of the mod. Once the new version has started, the old one is deleted from the .sky-myce-updates folder in your game directory, along with copies left by earlier updates and unused downloads, which frees up disk space.

## 2.8.0-beta-048 (2026-11-04)
- Wool Gemstones (off by default, under Mining): gemstone glass and glass panes in the Crystal Hollows, Dwarven Mines and Mineshafts are drawn as solid wool of the same colour so they stand out. Only the look changes; a pane still has its thin hitbox.

## 2.8.0-beta-047 (2026-11-02)
- Custom names now wrap in chat and in the NPC dialogue box instead of running off the edge, and the box no longer shows them twice.
- The menu takes up much less space: a slimmer sidebar, smaller Home tiles, each feature on one line with its on/off switch, and each feature's settings as divided rows in a single panel.
- In settings rows the control now sits next to the setting name, Pin is an icon, and Reset only shows on settings you have changed.
- Presets: Best performance, Balanced and Best looks (they set graphics, animations and chat media), plus a choice of NPC lines in the box or in chat. You'll find them on the Settings page or through search.
- Menu search now finds presets and commands too. Pick a command and it is placed in your chat box for you.
- What's New: Home lists what changed in this version, and the Daily Digest carries the full changelog.

## 2.8.0-beta-046 (2026-11-02)
- Commission Highlight: the blocks your open commissions need are highlighted and slayer mobs get an outline, Mineshafts included.
- Spread now only counts blocks that actually broke while you were mining them, only with a pickaxe or drill, and never inside the Catacombs. Its procs are animated too.
- Pickobulus now scans the veins around you and points you to the best one.

## 2.8.0-beta-045 (2026-11-02)
- /sm graphics now tells you your FPS, p95 frame time, how much CPU the menu itself uses and whether background blur is on.

## 2.8.0-beta-044 (2026-11-02)
- The Greenhouse now has its own workspace with Overview, Mutations, Shopping, Unlock guide and History tabs.
- Click a cell on the greenhouse grid to lock it. Plot cards have Plan best and Remove buttons, and Remove asks you to confirm first.

## 2.8.0-beta-043 (2026-11-02)
- Settings show the Basic options first. Advanced and Expert options stay folded away until you open them or search for them.
- Every setting gets a Reset button whenever it is not at its default.

## 2.8.0-beta-042 (2026-11-02)
- There is a new Animations setting, separate from the graphics mode.
- Home now shows search, your tools, favorites and the features you used recently.

## 2.8.0-beta-041 (2026-11-02)
- Text stays sharp in every graphics mode, and repainting the menu now costs about 4.5x less.
- The menu has six categories (Dungeons, Gameplay, Economy, Community, Appearance, Settings), and hovering one opens its submenu.
- /sm help is now searchable.

## 2.8.0-beta-040 (2026-11-01)
- Greenhouse: a Thunderling stops at 16,000 charge (stage 8) until it is discharged, and the reminders show you when.
