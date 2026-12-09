# Changelog

Every push to `main` is a release. Before pushing, add a `## [X.Y.Z] - YYYY-MM-DD`
section at the top with `- ` entries (minor for features, patch for fixes); if an
`## [Unreleased]` section is waiting, turn it into that section. GitHub tags it
and publishes the section as the release notes; a push or pull request
without one is refused (`[no release]` in the tip commit is the only exception).
Versions follow [Semantic Versioning](https://semver.org/). The full rule:
[StatusItemKit — Releases](https://github.com/nicholaspsmith/StatusItemKit#releases-every-push-is-one).

## [1.26.1] - 2026-12-09

- Updated StatusItemKit to 0.40.1
- Nothing noticeable in Mac Daddy.

## [1.26.0] - 2026-11-10

- Updated StatusItemKit to 0.40.0
- `IconTilePicker` can space its tiles evenly: given a `columnWidth` (`IconTilePicker.columnWidth(for:)` spreads them across the form) each tile sits in a column of that width whatever its name, and a long name shrinks slightly to fit instead of being cut off.

## [1.25.0] - 2026-11-10

- Updated StatusItemKit to 0.39.0
- New `MeterColor.healthAdaptive` (and `healthOnDark`): the usage ramp for a menu's bars and text. It is bright on a dark menu and deep on a light one, so it reads on both.
- The owl's pupils stand out from his eyes at every usage. The green-to-red ramp is now a brighter green (`#00860B`) deepening through orange to a strong red (`#A50000`), in place of a light orange-red that washed out against a tired, pink eye.

## [1.24.2] - 2026-11-03

- Updated StatusItemKit to 0.38.4
- A folding menu section with read-only rows (Battery Stats) no longer widens the menu when it opens. The menu starts just wide enough for the section's longest line, so its width stays the same whether the section is open or folded.

## [1.24.1] - 2026-11-03

- Updated StatusItemKit to 0.38.3
- Fixed a bug where clicking a folding menu heading did nothing in menus that auto-enable their items.

## [1.24.0] - 2026-11-03

- The status dot in keep-open menu rows now aligns with other items instead of being pushed to the right.
- Keep-open menu rows with status dots are no longer clipped at the end when the title is long.
- The Settings submenu has been replaced by a standard Preferences window (⌘,) that includes a Start at Login toggle and icon picker.
- Menus now stay open when you select an option, allowing you to make multiple changes without reopening the menu.
- Menu sections can now be folded away to hide their contents, and read-only information rows are always displayed in grey.

## [1.23.0] - 2026-11-03

- Picking an option leaves the menu open: Pimp Slap Now (Kill Now), Launder Now (Sweep Now), an interval or how long to keep downloads, a rule's threshold or duration, Yes / No on a suggestion, and Pimp Slap (End) / Ignore / Spare on a hoe. Ticks move and counts update in place; the duty's line follows
- A hoe you pimp slapped, ignored or spared stays in the open menu, greyed out and saying so ("— pimp slapped", "— ignored"), so nothing stale can be clicked; a new rule shows up in Rules at once
- The menu still closes for what opens something else: Quit, the "…" items, Open Pimp Cane, Open Activity Monitor, Open Log, a Welfare Queen's detail window, and the rows that ask first (crashing out, reaping zombies)
- Rows you can't click (counts, headings, notes) are always grey
- The Preferences window is now the one every Menumon app shares (same look; Start at Login, the note and the version come from StatusItemKit)

## [1.22.0] - 2026-11-02

- Holding modifier keys like ⌘⌥ now works correctly for navigation keys (arrows, Home, End, Page Up, Page Down, Forward Delete, Help); the `fn` flag is no longer incorrectly included in these combinations.
- The Apollo Monitor icon in the menu bar now displays the current level in grey when Accessibility permissions are not granted or the engine is unreachable, instead of going dark, so you can still see the level while it is unchangeable.
- The minute cue no longer waits for Menu Crane, causing Panes to move up by one second.

## [1.21.0] - 2026-11-02

- Crash-looping is **Crashing out** in Pimp Mode, and each row says what keeps restarting the process
- Clicking a row fixes it, after asking: ending a crash-looping process does nothing (it comes straight back), so Mac Daddy stops what restarts it. Your launchd agent is unloaded until you next log in, iOS Simulators are shut down, and a script or app of yours that keeps starting it is pimp slapped (quit). A macOS system service is left alone, with the reason. **Show Crash Report** opens its latest crash report when there is one
- What Federal Agents (Media Tracking) kills no longer shows as crashing out: launchd restarting it is expected. It also hits the iOS Simulator's copies, which is what put photoanalysisd on the list
- Settings… is now **Preferences…** (⌘,), and its window is Mac Daddy Preferences

## [1.20.0] - 2026-11-02

- Skanky Ass Hoes is now **Welfare Queens** (still Top Spawners in Normal Mode), since they have so many children
- Each row counts its children ("42 children", was "42 desc"), and the detail window's list is headed Children (grandchildren included)
- Downloads are **laundered** in Pimp Mode: "Downloads — laundered 11/2/26" and **Launder Now** (still swept and Sweep Now in Normal Mode)
- Media Tracking is **Federal Agents** in Pimp Mode (still Media Tracking in Normal Mode)
- The Processes section now lines up with the rest of the menu instead of being indented
- Welfare Queens moves down beside Hoes as its own line, naming the process with the most children ("Welfare Queens — node, 42 children")

## [1.19.0] - 2026-11-02

- The minute cue now appears one second earlier

## [1.18.0] - 2026-11-02

- Street Walkers (Lost Souls) is folded into Hoes (CPU Hogs): an orphaned process burning over 50% CPU for 10 minutes is now a hoe with no pimp (an orphaned process), listed with the other hoes and tagged "· no pimp", with Pimp Slap and Spare. It still notifies you once
- Pimp Slap Automatically (Banish Automatically) is now Hoes ▸ Auto Pimp Slap Hoes With No Pimp (Auto-End Orphaned Processes), and keeps your setting
- The menu loses its Street Walkers line

## [1.17.0] - 2026-11-02

- Menu Crane is now part of Mac Daddy: the **Pimp Cane** (Launcher in Normal Mode) opens apps, does arithmetic, converts units and finds emoji on ⌘Space, with ⌘↩ handing the query to Spotlight. Off on a new install
- **Settings…** (⌘,) opens a Settings window in place of the Settings submenu: Mode, Start at Login, and the launcher's on/off switch, hotkey, units, skin tone, emoji aliases and panel position
- On every launch Mac Daddy quits a running Menu Crane and turns off its login item. The first time, it copies Menu Crane's hotkey, units, skin tone, panel position, emoji aliases and usage, and turns the launcher on
- The launcher's ⌘↩ (Search in Spotlight) needs Mac Daddy allowed in Accessibility

## [1.16.0] - 2026-11-01

- The minute cue no longer waits for Monitor Lizard, so the apps after it each move up a second
- The minute-cue comment now describes what Panes does on the cue

## [1.15.0] - 2026-10-20

- The Icon picker has moved from the Settings submenu to the main menu, appearing directly below the Settings option and above Quit.

## [1.14.1] - 2026-10-20

- `install.sh` now hands the install to parity on a Mac parity syncs, instead of building a second copy of the app that macOS could launch in place of parity's. `PARITY=off ./install.sh` still builds it locally.

## [1.14.0] - 2026-10-20

- Menu bar icons now update more smoothly with significantly less impact on system performance.

## [1.13.0] - 2026-10-15

- The owl icon now supports custom pupil colors, allowing users to choose their preferred color instead of the default green-to-red gradient.

## [1.12.0] - 2026-10-15

- Carol now sleeps in the menu bar, with her eyes closing, body breathing, and Zs floating above her.

## [1.11.0] - 2026-10-15

- Carol's headband no longer gets cut off at the top of the menu bar icon.
- Carol's walking animation is smoother and more responsive to changes in her pace.

## [1.10.0] - 2026-10-15

- Carol now has a new walking animation that moves her across the menu bar at a slower, distinct pace from her running motion.

## [1.9.0] - 2026-10-09

- Carol's caterpillar icon now shows her headphones around her neck when SoundChain is not keeping her headphones connected to this Mac.

## [1.8.0] - 2026-10-08

- Mendoza now performs a grab animation every minute, opening and closing his bucket before returning to his resting position.
- The Menu Crane and Panes now appear in the menu after Homestead.

## [1.7.0] - 2026-10-07

- No user-visible changes.

## [1.6.3] - 2026-10-07

- Hoes no longer mistakes a command-line program that finished its work (an `ffmpeg` encode, a build) for one you force-quit, so it stops offering to auto-kill it. A command-line hoe that vanishes now counts only if Activity Monitor or the Force Quit window was in front, you ended it from the menu, or launchd restarted it; apps are unchanged

## [1.6.2] - 2026-10-06

- Ticking a checkbox in the menu no longer closes it: each duty's Enabled, the tracker Processes, Banish Automatically (Pimp Slap Automatically), and a rule's Restart After Kill, Skip While In Front and Paused, plus Settings ▸ Start at Login. The duty's line and the rule's "(paused)" update as you tick

## [1.6.1] - 2026-10-05

- New app icon: Menu Pimp as he looks in the menu bar

## [1.6.0] - 2026-10-05

- feat: a Settings submenu at the foot of the menu holds Mode along with Start at Login and the version, the same Settings submenu every Menumon app now has. Quit stays below it

## [1.5.0] - 2026-10-02

- New **Mode** setting (menu ▸ Mode) in place of the Icon picker. **Pimp Mode**, the default, shows Menu Pimp and speaks his language everywhere — menus, notifications, alerts and the process window: Hoes (CPU Hogs) are on the clock (running hot), Street Walkers (Lost Souls) are on the street (wandering), the busiest spawners are Skanky Ass Hoes (Top Spawners), and anything ended gets a Pimp Slap (Kill): Pimp Slap Now, Pimp Slap Hard (Force Quit), Restart After Pimp Slap, Pimp Slap Automatically (Banish Automatically), "Auto pimp slap …?" suggestions, "Pimp slapped runaway …" and the UA pimp-slap counts. **Normal Mode** shows the plain symbol and uses the standard terms in parentheses above. If you had picked the plain symbol icon, you start in Normal Mode. Log files read the same in either mode
- The menu is shorter: Media Tracking, Downloads, Street Walkers and Hoes are each one summary line ("Street Walkers — 2 on the street") with their controls in a submenu. A line goes bold when something is waiting on you and red when that duty is failing. Processes stays at the top, and its Zombies line only appears when there are some

## [1.4.0] - 2026-10-02

- New **Hoes** duty: lists third-party processes working the CPU (80% or more for 2 minutes) with **End** and **Ignore**. When you force-quit one while it's still hot, Mac Daddy suggests a rule to end it for you next time, guessing the threshold and duration from what it saw; **Yes**, **Adjust** or **No**. Force-quit it again and the rule tightens. Rules can be adjusted, paused, set to restart a launchd job, or skipped while the app is in front. macOS's own programs are never touched
- The `ua-watchdog` launchd agent from Apollo Monitor is now three built-in Hoes rules (shown only when Universal Audio software is installed): an orphaned UA Mixer Helper at 80% is killed at once, the UA Mixer Engine at 98% for 2 minutes, anything else UA at 90% for 1 minute, and the mixer engine is kickstarted so Apollo audio comes back. The installer and Mac Daddy retire the agent, its log carries on, and if you had disabled it the rules start paused. Unlike the agent, they only run while Mac Daddy is running

## [1.3.0] - 2026-10-02

- feat: once a minute Menu Pimp grins, showing white teeth with a gold gleam sweeping across them, in turn with the other animated Menumon mascots
- Mascot renamed: Mac Daddy (the app) is run by Menu Pimp, the Mac Daddy of the menu bar

## [1.2.0] - 2026-10-01

- Mac Daddy's menu-bar icon is now his illustrated mascot; the hat turns amber then red as the process count climbs

## [1.1.2] - 2026-10-01

- Mac Daddy keeps working if a private macOS function it uses goes away (Lost Souls then skips only its responsible-process check)

## [1.1.1] - 2026-10-01

- Lost Souls no longer flags Safari/WebKit tabs, virtual machines, other XPC services, app extensions or macOS's own background programs, and leaves alone helpers that a background service or their own app is responsible for
- Time asleep (or with Lost Souls turned off) no longer counts toward the 10 minutes; turning Lost Souls off and on starts afresh
- End works on programs that rename themselves, and checks it is still the very same process (start time, no parent, yours) before each signal; if it isn't, a ⚠ says so instead of ending something else
- The "Not allowed to end …" warning clears once that process is gone, after a later End works, or when Lost Souls is toggled
- Several lost souls at once get one notification; the menu lists the 8 hungriest plus "and N more…"; Banish Automatically notifies once per process

## [1.1.0] - 2026-10-01

- New **Lost Souls** duty: spots any of your own processes that has been orphaned (no parent) and burning more than 50% CPU for 10 minutes, notifies you once, and lists it in the menu with **End** and **Spare**. Apps, launchd jobs and normal background daemons are left out
- **Banish Automatically** (off by default) ends a lost soul once it has been listed for 30 minutes, and tells you it did
- The Godot-specific reaper is gone, replaced by this general version (a hung headless Godot run is just another lost soul); your Godot Reaper on/off setting carries over

## [1.0.2] - 2026-10-01

- Zombies: "Quit <parent>" is never offered for system processes (loginwindow, WindowServer, Dock, Finder and friends) or Mac Daddy himself, asks before quitting, re-checks the process is still the same one, and shows a ⚠ line if macOS refuses
- The process count no longer needs to start `ps`, so it keeps working (and Mac Daddy keeps sweating) when the process table is full; it now counts exactly what `ps -u $USER` and the per-user limit count
- Downloads counts a file's age from the later of when it was modified and when it arrived in Downloads, so freshly unzipped or copied old files are no longer trashed straight away
- Godot Reaper only looks at your own processes
- The installer no longer aborts if you press Ctrl-D at the Start at Login question
- README and design notes describe the Zombies action as it really works

## [1.0.1] - 2026-10-01

- The installer no longer stops halfway if the old godot-headless-reaper script can't be moved to the Trash; it tells you to delete it by hand
- The installer leaves a real (non-link) copy of an old app alone with a warning, and warns when an old app's login item can't be turned off
- README: Downloads sweep timing explained (checked every 30 minutes, swept at most once a day), and the uninstall steps now turn Start at Login off first

## [1.0.0] - 2026-10-01

- First release. One menu-bar app in place of Media Tracking Killer, Download Recycler and Process Monitor, plus the godot-headless-reaper agent
- Mac Daddy's suit and sweat follow your process count; he tips his hat or flashes his chain after a sweep and sleeps when every cleanup is paused
- Settings carry over from Media Tracking Killer and Download Recycler on first launch
