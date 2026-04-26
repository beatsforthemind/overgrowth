OVERGROWTH — audio track drop zone.

Drop MP3 files into this folder, then list them in src/audio/tracks.js.
On web build (`npx expo export -p web`) these are copied verbatim to the
output `dist/audio/` and served by URL.

Reserved track names (the engine treats these specially):

  menu       — boot stinger. Plays once on game launch, then menuloop starts.
  menuloop   — title screen loop. Plays on repeat while on title.
  floor3     — Floor 3 in-game music. Also plays on the ending and gameover.

Anything else you list in tracks.js is automatically part of the random
in-game pool: while the player is on Floor 1 or 2, the engine picks one,
plays it once, waits a random 25–75 seconds, then picks another.
