# DubTitlerr subtitles

English "dubtitles" — a transcript of the English dub audio, timed to picture — for
anime episodes. The set started with [One Pace](https://onepace.net/); the table below
is the [current set](#whats-here), rebuilt with each update. Produced by
[DubTitlerr](https://github.com/XenaRathon/DubTitlerr): Whisper transcription, glossary
correction, and an LLM repair pass over low-confidence lines.

## Status: work in progress, unreviewed

**Every file in this repository is machine output that has not completed human
review.** Nothing here should be read as "checked" or "finished" — it is exactly what
the pipeline produced, published as-is so it is useful to someone sooner than a fully
reviewed release would be. Every episode in every manifest is marked
`"status": "unreviewed"`, for every show, not just the first one published.

Concretely:

- an episode appears here once DubTitlerr has muxed a dubtitle track into it
  (`.dubtitles.done` is valid for the current file) — that is the only bar it clears;
- most lines were never flagged for review at all (repair only questions a line it is
  unsure about); the ones that were flagged may or may not have a human verdict yet;
- expect occasional wrong names, mistimed lines, or repair mistakes that a review pass
  would have caught. If you spot one, an issue or PR against the affected episode's
  files is welcome.

A future, separate release will carry a stricter guarantee — every line the pipeline
was unsure about has been read and judged by a human — once review catches up. This
repository will say so explicitly when that happens; until then, treat everything here
as a draft.

## What's here

<!-- shows-table:start -->
Last updated 2027-01-02: **2105 episodes across 49 shows**, 1 of 2105 partially reviewed. Episodes and shows are added automatically as DubTitlerr finishes them, and this table is rebuilt from `manifest/` with each update. `manifest/` has the full per-episode list.

| Show | Episodes |
| --- | ---: |
| One Pace | 499 |
| Yu-Gi-Oh! Duel Monsters (2000) | 221 |
| JoJo's Bizarre Adventure (2012) | 197 |
| Digimon Digital Monsters (1999) | 103 |
| Sword Art Online (2012) | 98 |
| Attack on Titan (2013) | 86 |
| Is It Wrong to Try to Pick Up Girls in a Dungeon (2015) | 77 |
| Fullmetal Alchemist (2003) | 62 |
| Digimon Tamers (2001) | 52 |
| SPY x FAMILY (2022) | 45 |
| The World God Only Knows (2010) | 40 |
| Death Note (2006) | 37 |
| Kaguya-sama Love Is War (2019) | 37 |
| The Devil Is a Part-Timer! (2013) | 37 |
| Reborn as a Vending Machine, I Now Wander the Dungeon (2023) | 36 |
| KonoSuba God's Blessing on This Wonderful World! (2016) | 33 |
| Demon Slayer Kimetsu no Yaiba (2019) | 30 |
| Trigun (1998) | 27 |
| Cowboy Bebop (1998) | 26 |
| Campfire Cooking in Another World with My Absurd Skill (2023) | 24 |
| JUJUTSU KAISEN (2020) | 24 |
| Delicious in Dungeon (2024) | 23 |
| One Piece (1999) | 18 |
| Chained Soldier (2024) | 14 |
| Monster Musume Everyday Life with Monster Girls (2015) | 14 |
| Chainsmoker Cat (2026) | 13 |
| JoJo's Bizarre Adventure (1993) | 13 |
| Lazarus (2025) | 13 |
| Akiba Maid War (2022) | 12 |
| And You Thought There Is Never a Girl Online (2016) | 12 |
| Chainsaw Man (2022) | 12 |
| Chillin' in Another World With Level 2 Super Cheat Powers (2024) | 12 |
| DAN DA DAN (2024) | 12 |
| Hensuki Are you willing to fall in love with a pervert, as long as she's a cutie (2019) | 12 |
| I Parry Everything (2024) | 12 |
| I'm in Love With the Villainess (2023) | 12 |
| Is It Wrong to Try to Pick Up Girls in a Dungeon On the Side Sword Oratoria (2017) | 12 |
| KonoSuba An Explosion on This Wonderful World! (2023) | 12 |
| Life With an Ordinary Guy Who Reincarnated Into a Total Fantasy Knockout (2022) | 12 |
| MARRIAGETOXIN (2026) | 12 |
| More than a Married Couple, but Not Lovers (2022) | 12 |
| My Status as an Assassin Obviously Exceeds the Hero's (2025) | 12 |
| Yamada's First Time B Gata H Kei (2010) | 12 |
| #I'm Looking for Zombie (2026) | 10 |
| Combatants Will Be Dispatched! (2021) | 8 |
| Darker Than Black (2007) | 5 |
| Arcane (2021) | 1 |
| BEASTARS (2019) | 1 |
| Demon Lord 2099 (2024) | 1 |
<!-- shows-table:end -->

Community-contributed episodes are included (unreviewed, like the rest); their `.ass` files are stored as `.ass.xz` — unpack one with `xz -dk "Episode.ass.xz"` or `xz -dc "Episode.ass.xz" > "Episode.ass"`.

Show folders carry the show's TheTVDB id (for example `Trigun (1998) {tvdb-77680}`)
except One Pace, which has none.

`manifest/<Show>.json` lists every episode covered so far for that show, one entry per
episode:

```json
{
  "show": "Trigun (1998) {tvdb-77680}",
  "season": "Season 00",
  "episode_title": "Trigun (1998) - S00E01 - Trigun the Movie Badlands Rumble",
  "duration_seconds": 5433.261,
  "status": "unreviewed",
  "sha256": "9817ba368f29398b028da8c27fb1b2d6054bfc8a43fcf2671a482737bd73050e",
  "source": "675092153:1788874348.8362608"
}
```

`duration_seconds` is there as a matching aid — compare it against your own copy of
the episode to confirm you have the right release before applying its subtitles.
`sha256` is a hash of exactly what is published for the episode, and `source` is a
fingerprint of the video file it was made from; the publisher uses them to tell when an
episode needs republishing, and you can ignore them.

## Layout

```
subtitles/<Show>/<Season>/<Episode>.srt   — dialogue, SubRip format
subtitles/<Show>/<Season>/<Episode>.ass.xz — the same dialogue, Advanced SubStation Alpha, compressed with xz
manifest/<Show>.json                      — one entry per episode: season, title, duration
```

Episodes are named `<Show> - SxxExx - <Episode Title>`. The release tags a media file
carries (resolution, source, codec, group) are stripped: they describe somebody's encode,
not the episode.

Pick whichever format your player or muxing tool expects — the `.ass` files carry
subtitle styling (font, size, colour) that `.srt` doesn't support, but the dialogue
content is the same either way.

Episode filenames follow the same `Show - SxxExx - Title` convention as the manifest, so
they line up directly with a matching video file (or an existing fansub `.ass`/`.srt`)
that follows it.

## Reading a compressed .ass file

The `.ass` subtitle files are stored compressed as `.ass.xz` to keep the repository
small. The `.srt` files stay readable as plain text. To get a readable `.ass`, decompress
one before opening it in a player or muxing tool:

```sh
xz -dk "Episode.ass.xz"                    # writes Episode.ass, keeping the .xz
xz -dc "Episode.ass.xz" > "Episode.ass"    # or write the decompressed file anywhere
```

The manifest records both files for each episode (`files.ass` and `files.srt`), with
`files.ass.sha256` over the compressed `.ass.xz` and `files.ass.uncompressed_sha256`
over the decompressed `.ass`.

## What this is not

This is not a translation — the underlying dialogue is each episode's own English dub
audio, transcribed and lightly corrected. This repository does not include any video or
audio; the subtitle files are timed against the releases named in the manifests and are
meant to be played alongside them.
