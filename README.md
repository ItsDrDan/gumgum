# GumGum: The Longening

A fan game for the [ValoraPlays](https://www.twitch.tv/valoraplays) community. Play: https://itsdrdan.github.io/gumgum/

One file (`index.html`), no build step, all art drawn in code. Lore from the [ValoraPlays Wiki](https://valoraplays.fandom.com/).

URL options: `?chat=channel` connects Twitch chat (read only), `?mute=1` starts silent, `?ch=1` to `?ch=7` starts at a chapter, `?nocut=1` skips the cutscenes, `?auto=1` runs the test bot.

Chat gremlins and mystery boxes appear in every chapter (`newGrem`, `BOX` in the page). With chat connected, gremlins borrow the names of people who chatted lately. When about 1 in 5 of the people chatting post the same channel emote, it sets off a power (`POWERS`, `emotes`). Emote pictures load from Twitch and BetterTTV, with drawings as a fallback, and are not stored here.

## GumGum Grand Prix (`race/`)

A race that Twitch chat plays by typing: https://itsdrdan.github.io/gumgum/race/

Up to 100 racers. Chat types `!race` to join, then `!boost`, `!hork`, `!stretch`, `!cheer name` and `!cheer harlow`, and dresses up with `!color`, `!hat`, `!outfit`, `!pattern`, `!eyes` and `!random`. `!wear pirate` puts on a whole costume and `!unlocks` shows what a viewer is closest to earning. The streamer and mods type `!start`, `!go`, `!stop` or `!kick name`. Press C for the controls.

URL options: `?chat=channel` connects chat (read only, no login), `?auto=1` keeps races going, `?bots=12` adds practice racers, `?mute=1` starts silent. Looks are saved in the browser, with a backup button. It has no voice clips.

Racers pick up item boxes and type `!use`; an unused item fires by itself after 11 seconds. When enough different people post the same channel emote during a race (about 1 in 5 of those taking part), it sets off a power that hits everybody. The lists are `ITEMS` and `POWERS` in the page. Emote pictures load from Twitch and BetterTTV, with drawings as a fallback, and are not stored here. People who chat without racing show up in the stands as gremlins with their names. The controls panel has a button that sets off a random power.

There are 162 looks. Some unlock by racing, winning, finishing in the top 3, landing horks, tangling or coming last, and every winner opens a prize crate with one random locked look. Unlocks live only in the streamer's browser.

## GumGum's Closet (`closet/`)

A phone page for viewers: https://itsdrdan.github.io/gumgum/closet/ (the lobby shows a QR code for it). They dress up a GumGum and copy one line, such as `!wear teal cow mayo robe hearts`, to paste in chat. The order is color, pattern, hat, outfit, eyes. The page sends nothing anywhere and cannot tell what a viewer has unlocked. It shares its drawings and look names with `race/index.html`, so always publish the two together.

## Adding real sound clips

Put short mp3, m4a or wav files in `sounds/` and list them by slot in `sounds/clips.json`, for example `{"hork": ["hork1.mp3", "hork2.mp3"], "meow": ["merlin.mp3"]}`. A clip replaces the made-up noise for that slot, and a slot with several clips picks one at random.

Slots: `hork`, `gulp` (eating), `babble` (GumGum talks), `bonk`, `meow` (Merlin), `horn` (airhorn, riot), `fan` (win), `sad`, `trevor`, `hug`. Voice lines play one at a time over quieter music. Their slots start with `v_` and are listed next to `CLIP` in `index.html`.

The current clips come from the ValoraPlays Discord soundboard, used with the uploaders' permission.

Everything in this folder is public. Only add a voice clip if that person agreed, and nothing from songs, movies or shows.

Not a study game. Keep `"display": false` in `meta.json` so it stays off the Study Hub.
