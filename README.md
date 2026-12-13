# Hailer

A water/rain-themed World of Warcraft (retail) addon.\
It greets people who join your guild, group or communities.

## Features

- **Guild**: separate "New Member" and "Came Online" greetings.\
  Each one is set up on its own.
- **Party / Raid** and **Instance Group** greetings.\
  Instance groups are dungeon, raid and M+ premade groups.\
  It greets whoever joins your existing group.
- **Communities**: greets Community members coming online.\
  It only whispers them.\
  Blizzard blocks addons from posting in Community chat.
- **Friends**: greets in-game and Battle.net friends.\
  It greets them as they come online, by whisper only.\
  There's no chat channel for a friends list.
- **Custom Channels**: best-effort greetings in named channels.\
  Those are channels such as Trade and General.\
  WoW has no "channel join" event.\
  So it greets the first message from each name per session.
- **Message pools** with built-in presets.\
  Placeholders: `{name}`, `{class}` and `{level}`.\
  Greetings are picked at random, so they don't repeat.
- **Cooldown and chance-to-greet** for each scope.\
  Both have a little randomness.\
  That way it doesn't fire like clockwork.
- **Ignore list**.
- **Draggable minimap icon**, with an Addon Compartment entry.
- **A custom water/rain themed UI** with animated rain.\
  It has a caustics-textured background.\
  Every greet shows a ripple "splash".

## Installation

Drop the `Hailer` folder into `Interface/AddOns/`.

## Usage

`/hailer` or `/hl` opens the settings window.\
Everything else is set up there.

No external libraries: it's a single self-contained addon.\
It uses plain SavedVariables and a hand-rolled minimap button.\
Its options window is hand-rolled too.

## Credits

- [Agave](https://github.com/blobject/agave) font, used for the title.\
  Its license is the SIL Open Font License 1.1 (see `Fonts/LICENSE`).
