# DIALTHRO release notes

> Rogue of Thrones: a multiplayer maze game in ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip and
Setup.exe) and is shipped in the package as DIALTHRO\DIALTHRO.RLN.

## v0.2.2 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALTHRO now places the cursor again before a line gets
  that long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.
- No more stray letters after a screen transition. An update could stop
  halfway, and what it left out stayed on the screen.
- The Oathblade's power is described in full. The end of the line was cut
  off.

Nothing else has changed. Characters, the realm and your settings stay as
they are.

## v0.2.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALTHRO.MSG. The old file is saved in
  DIALTHRO\BACKUP as well.
- Uninstall from Windows Settings > Apps. Characters and the realm stay
  unless you tick the box to delete them.
- The game itself is the same as v0.2.

## v0.2 (2026-12-25) Music, and gold worth having

> Install over v0.1 with the BBS shut down. Characters, the throne and the
> chronicle carry over.

Music and sound
- Eleven original tunes: one for each region, the title, the Moth Market,
  the Long Dark, the masters, a coronation and a death. Up to four voices,
  and a war drum that joins in when you fight.
- 28 sound effects in stereo, from where they happen: a chest on your left
  is heard on your left, a fight down the hall is quieter.
- Your terminal is asked what it can play. DialComm and current SyncTERM
  play everything; older SyncTERMs play the melody as ANSI music. If
  nothing is found, nothing is sent.
- N turns sound to everything, effects only or off. C has a test tune, and
  a way to choose ANSI music by hand for other terminals. Kept for next
  time.
- Voices stay together: the game times each terminal and makes up for the
  pauses it leaves between notes.

Gold
- The Moth Vault, in every Moth Market: D brings gold in, W takes it out.
  Thieves and death can't reach it, and it outlives your character.
- $ gives gold to the person next to you.
- Bounties: P, choose a name, $. Everyone can add to it, and whoever kills
  them takes it all. The WANTED list is on the Legends page.
- For sysops who want it: gold for paid BBS credits, at a rate you set.
  Off as delivered. Gold never turns back into credits.

Settings
- Nine new ones: sound allowed, sound at first, music volume, effects
  volume, vault open, share the vault keeps, giving gold, smallest bounty,
  gold per BBS credit. All work at once.

Fixed
- Answers a terminal sends by itself could be taken for key presses.

## v0.1 (2026-12-25) First release

> Everybody plays in the same maze at the same time

The game
- One shared world in real time: up to 64 callers walk, fight, talk and
  betray each other in the same mazes. Keys act at once, no ENTER.
- Four regions and a throne room, 9 levels as delivered (5 to 17 by
  setting), with new mazes, treasure and creatures every time. Walls move
  while you are inside, and nobody is ever cut off.
- Six houses with their own banner, words and gift; four callings, each
  with a power of its own; 40 character levels.
- 24 creatures, five of them masters who seal the way down.
- 14 weapons (six named blades), 8 armors, 8 charms, 8 potions and 8
  scrolls whose looks mean something else on every board.
- Torches burn down. When the Long Dark falls they shrink, the dead rise
  and every kill counts double.
- Oaths: sworn friends share what they win and can't hurt each other, until
  one of them breaks the oath, strikes three times as hard and is marked
  OATHBREAKER in front of the whole realm.
- The Hollow Throne: kill the king, hold the throne, wear the crown, tax
  everybody's gold and post a decree on the title screen.
- Hall of Legends, influence of the six houses, and a Chronicle of deeds.

Talking
- Local chat (T) reaches everyone within 60 feet, with the distance shown
  and speech bubbles over people's heads. A little farther off they hear
  only scraps. The distance is a setting.
- Global chat (G) reaches the whole realm and the title screen.
- Read back what was said (H); see who plays and mute people (P).

The picture
- Light and shadow, flickering torches, water, lava, fire, snow, spells
  that light up the walls, and numbers that float up from every blow.
- V switches to a first-person view through your own eyes, drawn in ANSI.
- Nine transitions, a fall down a stone shaft between levels, a scene for
  every region, a coronation, and a title under a black sun.
- Works on any 16-color ANSI terminal; 256 colors for terminals that have
  them. Callers choose colors, effects and view, and it is remembered.
- Only what changes is sent, never more than the caller's line can take.

For the sysop
- 48 settings on three setup screens inside the game (keys 1, 2 and 3 on
  the title screen). Changes work at once, also for people in the maze.
- 0 on the title screen begins a new realm.

Safety
- Every setting and every loaded character is range-checked. The realm file
  is written through a temporary file and checked with a CRC; a damaged one
  is set aside as DIALTHRO.WLD.BAD.
- A DIALTHRO.MSG from another version turns the game off with an audit
  trail note instead of reading wrong settings.
- Hanging up saves the character and gives the line back clean.

Testing
- Every build first runs the test suite: 8.8 million checks on the rules
  with bots pressing everything, 1,311 screen updates replayed on an
  independent terminal, and the real module on a stand-in BBS with eight
  callers.
- Not yet run on a live board.
