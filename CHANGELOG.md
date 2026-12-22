# OnAir

## 1.0.5

- Ready for Retail 12.1.7 and 12.2.0 (PTR), and for WoW Forever 1.60.1 and 1.60.2 (PTR).
- Fixed whispers while live: a reply (R, /r, Tab), a click on a name in chat and a whisper tab went to
  the alias, so nobody got them. They now reach the real player, and the chat box still shows only the
  alias.
- "Chat" on with "Interface text" off: the chat box's "Tell ..." line now reads the alias too.
- Off the air, the right-click menu in chat no longer mixes up a real player with somebody whose alias
  was the same word.
- Pet names above heads: OnAir now finds name switches that a new game version adds.
- An error in a clock or an animation is reported once, never over and over.

## 1.0.4

- Fixed "Interface action failed because of an AddOn" (in BugSack: "AddOn 'OnAir' tried to call the
  protected function") in dungeons, raids, boss fights, Mythic+ and PvP matches. There the game
  doesn't let addons read the guild message of the day, and OnAir asked for it with every tooltip.
  OnAir now keeps a copy of the message and asks the game only where it's allowed. The message is
  hidden as before.
- /onair check: says when the game is keeping the message of the day from addons.

## 1.0.3

- Custom page: a fixed alias now works with that person's group switched off, so you can hide one
  person and nobody else. It works from the moment you add it, also before OnAir has met them, and
  a realm can be typed with or without its spaces.
- Custom page: you can now type a Battle.net friend's BattleTag, with or without the number. Their
  real name, BattleTag and characters all read that alias. A fixed alias on a friend's character
  does the same. The page now says what to type.
- Privacy fix: changing a name setting while live could show Battle.net friends' BattleTags until
  the game next reported them. They now stay masked.
- New switch, "Guild window messages": messages in the Guild & Communities window read "(hidden)",
  apart from the name switches. On by default.
- New switch, "Guild message of the day": hidden in the guild window, in every chat window and in
  the tooltips that show it. A community's message is hidden in its chat too. On by default.
- "Guild names" off: a guild's or community's name now stays whole. A word in it that's also a
  player's name no longer turns into that player's alias.
- A group switched off now brings back real names for its chat senders too.
- WoW Forever: surnames no longer stay behind. A name reads only its alias, also when the first name
  and surname come from different people, when the name is cut to fit, and in EllesmereUI's
  "A. Smith" format. A surname on its own stays, because many are everyday words (Frost, Mage).
- /onair check: lists half-hidden names on WoW Forever, and says where the message of the day stands.

## 1.0.2

- EllesmereUI damage meters (its newest version): the names on screen are masked in combat again.
  Your own row reads your alias, a player OnAir has seen out of combat reads theirs, and anyone else
  reads "Crew Member".
- Fixed a Lua error in combat: the game can hide a whole list from addons (a community's members),
  and OnAir now reads it again later instead.

## 1.0.1

- Mythic+ keys: fixed an error from the group finder (in a key, the game hides some numbers from
  addons).
- EllesmereUI nameplates: an interrupted cast reads "Interrupted", never the real name of the player
  who kicked it.
- Shield: "Hide the minimap" hides its icons too (quests, mail, flight points), also with
  EllesmereUI's minimap. In combat the game doesn't let addons hide it, so it hides when combat ends.
  /onair check shows where it stands.
- Shield page: the text no longer overlaps.
- Camera: zoom speed is now yours. Switching presets keeps it, and it works with the camera off. A
  zoom speed that came with a preset goes back to the game's once. Changing any other camera setting
  while the camera is off turns it on.
- YouTube chapters: a moment less than 10 seconds after the chapter before is left out (YouTube's
  rule), and the window now says which. That note is no longer part of the text you copy.

## 1.0.0

The first release.

- Streamer & recording mode for Retail and WoW Forever: player names in your interface become aliases,
  and ending the broadcast puts every real name back at once (no reload).
- Whose names: you (your stage name, on every character), your party and raid, everyone else,
  Battle.net friends (real names and BattleTags), guilds and communities, pets and minions. Cast names
  from four themes, your own templates ({me}, {n}, {role}, {class}, {owner}), or a fixed alias for a
  player. The same player keeps the same alias every session.
- Where: chat (senders, names inside messages, whispers), nameplates, unit and raid frames, tooltips,
  damage meters (Blizzard's and EllesmereUI's, also in combat), the character, friends, guild, group
  finder and mail windows, and other addons' frames and text.
- NPC names: real, a generic label (Enemy / NPC / Boss, in your own words) or hidden.
- Names above heads: while live, friendly players get name-only plates that show their alias. An
  optional blank name font takes every name off every head (it needs a logout to switch).
- Going live: the console (/onair), the minimap button, the Deck and key bindings. A preview first if
  you like; old chat lines can be wiped when you go live.
- Stream chat: a clean chat window over yours while live, only the lines you pick, names swapped.
- Moments: a clock from 00:00, markers by themselves (bosses, keys, deaths, levels, achievements, epic
  loot, PvP), a Mark key, and exports as YouTube chapters or a marker list.
- Shield: while live, whispers from strangers wait until you end (with an auto-reply if you like), and
  their invites, duels and trades are declined. Can hide your zone, zone banners and minimap.
- Camera: presets, zoom, field of view, shoulder offset, tilt, smoother follow and a slow orbit; always
  or only while live, with your own camera settings back after.
- The Deck: a small control bar that stays with the UI hidden (Alt+Z), with quick settings on hover.
  It can tuck away to a small handle.
- Four looks: Viewfinder, Vision mixer, Film slate and Studio. The console, the Deck, the stream chat
  and the go-live moment all follow.
- Edit layout: place the stream chat and the Deck on a grid, with snapping.
- /onair check: looks for real names still on screen.
- No libraries. The game settings OnAir changes while live come back as you had them.
