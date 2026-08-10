# Developer & Modder Guide

Technical documentation for extending **Mind the School**. Everything here is
mod-capable: content is driven by keys, conditions, and effects, and mods register
through the same paths as the base game.

## Guides

- **[Building Situations](Building-Situations)** — a *Situation* is an ongoing
  problem or development the player influences through a bidirectional progress bar
  and narrative hints, ending in a positive or negative resolution. This is the
  system that replaced quests. Covers bars, thresholds, passives/measures, teasers,
  event pools, resolutions, effects, hot-reload, and the full mod workflow.
- **[Building Unlockables](Building-Unlockables)** — an *Unlockable* (rule, club, or
  building unlock) is a Situation with a PTA-vote layer pre-built on top. Covers the
  injected vote/cancel/persuade measures, faction bars, money escrow, upgrade
  chains, unlock effects, and pictograms. **Read the Situations guide first** — an
  Unlockable *is* a Situation.

## How the pieces fit together

- **Situations** are the core player-guidance system (the bar + hints).
- **Unlockables** build on Situations to gate permanent unlocks behind a PTA vote.
- **Pictograms** are descriptive preview marks on bars/unlockables.
- **Events** are injected into building pools while a Situation is active.

All four are registered inside the start/after-load *lifecycle wave*; mods queue
their loader with `register_start_method(...)`. Image paths (thumbnails, teaser
images, pictogram icons) are auto-redirected to the active mod's folder.

## About these pages

The two guides above are **generated from their source in the codebase**
(`game/scripts/situations/` and `game/scripts/journal/`), so the wiki never drifts
from the code. Do not edit them directly on the wiki — edit the source and re-run
the build (see the repo's `wiki/README.md`).
