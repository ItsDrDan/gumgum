# GumGum: The Longening

A fan game for the [ValoraPlays](https://www.twitch.tv/valoraplays) community. Play: https://itsdrdan.github.io/gumgum/

One file (`index.html`), no build step, all art drawn in code. Lore from the [ValoraPlays Wiki](https://valoraplays.fandom.com/).

URL options: `?chat=channel` connects Twitch chat (read only), `?mute=1` starts silent, `?ch=1` to `?ch=7` starts at a chapter, `?nocut=1` skips the cutscenes, `?auto=1` runs the test bot.

## Adding real sound clips

Put short mp3, m4a or wav files in `sounds/` and list them by slot in `sounds/clips.json`, for example `{"hork": ["hork1.mp3", "hork2.mp3"], "meow": ["merlin.mp3"]}`. A clip replaces the made-up noise for that slot, and a slot with several clips picks one at random.

Slots: `hork`, `gulp` (eating), `babble` (GumGum talks), `bonk`, `meow` (Merlin), `horn` (airhorn, riot), `fan` (win), `sad`, `trevor`, `hug`. Voice lines play one at a time over quieter music: `v_wiener`, `v_eat`, `v_long`, `v_lose`, `v_hork`, `v_boost`, `v_win`, `v_bite`, `v_hug`, and the cutscene lines `v_tiny`, `v_feast`, `v_butt`, `v_cult`, `v_join`.

The current clips come from the ValoraPlays Discord soundboard, used with the uploaders' permission.

Everything in this folder is public. Only add a voice clip if that person agreed, and nothing from songs, movies or shows.

Not a study game. Keep `"display": false` in `meta.json` so it stays off the Study Hub.
