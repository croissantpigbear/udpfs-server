UDPFS Server for OPL-RA (Windows)
=================================

Nothing to install: Python is included.

1. Keep this whole folder together (UDPFS Server.exe, app, python).
   Put it anywhere, for example C:\UDPFS Server.
2. Double-click UDPFS Server.exe.
3. Pick your OPL folder (E:\PS2) - or a disk image - and press Start.
4. First time only: press "Allow through firewall" and say Yes.

If Windows SmartScreen says it "protected your PC": More info > Run anyway.
(The program is not signed.)

OPL Library.exe (or the "OPL Library..." button): your games in one list.
Rename a game, edit its info by hand, fetch info (genre, release date,
developer, players, description) from the PS2 OPL CFG Database, and
compress ISOs to ZSO. Game settings and memory cards are never touched;
changed CFG files are backed up to CFG\info-backup.
Fetch info also fills what that database lacks (publisher, genre,
description...) from the libretro database. Check Redump reads each game
and compares its checksum with Redump's list of good dumps: verified, not
a Redump dump (patched, trimmed or damaged), or not in Redump. CD games
can only be size-checked (Redump keeps CDs as .bin).
Click games to tick them (Shift-click for a range, Select all or Ctrl+A
for every game shown); Fetch info and Compress use the ticked games, or
all games when none are ticked.

RetroAchievements: the window also runs xeRAbora. It finds xerabora in
Downloads or on the Desktop, or press Download in the RetroAchievements
box. With "Start xeRAbora with the server" ticked, Start runs both.
The achievement count in OPL's games list needs the xeRAbora that Download
gets. If you have an older one, press Download once. Then, on xeRAbora's page,
under SETTINGS, save your Web API key and choose the folder with your games.

The dot turns green when the PS2 talks to the server. Keep the window
open while you play. "Open with Windows" starts it minimized at login,
already serving.
