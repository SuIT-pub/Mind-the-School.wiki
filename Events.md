> **Audience:** Developers writing *Mind the School* content — the scenes players
> reach by exploring buildings and by story triggers. This guide covers how an event
> is **defined** (its pool, priority, gates and dynamic values) and how its **scene
> label** is written, plus fragments, backgrounds, seen-tracking and injected
> situation events.
>
> **Scope:** The event system (`event.rpy`) and how content files wire it up. Events
> lean on the other systems, each with its own guide:
> [Conditions](Conditions) (gates),
> [Selectors](Selectors) (dynamic values),
> [Effects](Effects) / [Modifiers](Modifiers)
> (consequences), [Options](Options) (behavior flags), and
> [Situations](Building-Situations) (pools).

---

## Quick start

An event has **two halves**: a **definition** (metadata: where it can fire, when,
with what values) and a **scene label** (the actual Ren'Py scene). The definition's
event string *is* the label name.

```python
# 1) Definition — registered into a location+action pool.
init 1 python:
    set_current_mod('base')
    my_event = Event(3, "cafeteria_snack_chat",              # priority 3, label name
        TimeCondition(daytime="d"),                          # gate: daytime only
        RandomListSelector("topic", "coffee", "tea"),        # dynamic value → <topic>
        Pattern("main", "images/events/cafeteria/snack_chat/<topic> <step>.webp"),
        thumbnail="images/events/cafeteria/snack_chat/coffee 1.webp")
    cafeteria_events["order_food"].add_event(my_event)       # into the pool

# 2) Scene label — same name.
label cafeteria_snack_chat(**kwargs):
    $ begin_event(**kwargs)
    # ... show images, dialogue, menus ...
    call change_stats_with_modifier('cafeteria', happiness=SMALL) from _e1
    $ end_event('new_daytime', **kwargs)
```

---

## Contents

1. [What is an Event?](#1-what-is-an-event)
2. [The two halves](#2-the-two-halves)
3. [EventStorage — pools, locations, priorities](#3-eventstorage--pools-locations-priorities)
4. [The Event definition](#4-the-event-definition)
5. [Priorities](#5-priorities)
6. [The mixed argument list](#6-the-mixed-argument-list)
7. [Images: Patterns & backgrounds](#7-images-patterns--backgrounds)
8. [Registering events](#8-registering-events)
9. [The scene label](#9-the-scene-label)
10. [Changing stats in an event](#10-changing-stats-in-an-event)
11. [Fragments, composites & selects](#11-fragments-composites--selects)
12. [Seen-tracking, gallery & replay](#12-seen-tracking-gallery--replay)
13. [Injected situation events](#13-injected-situation-events)
14. [Modding events](#14-modding-events)
15. [Conventions](#15-conventions)
16. [Troubleshooting](#16-troubleshooting)
17. [Reference tables](#17-reference-tables)

---

## 1. What is an Event?

An **Event** is a scene the player can reach. Most events live in a **location +
action pool**: when the player visits a building and picks an action (`look_around`,
`order_food`, `patrol`, …), the pool selects an available event and runs it. Events
fill the sandbox; they gate on the world state and vary their content with dynamic
values.

An event is **available** when all its conditions are fulfilled. Among available
events, **priority** decides what runs (see §5). If nothing is available, the pool's
**fallback** runs.

---

## 2. The two halves

Every event is two things that share a name:

1. **The definition** — an `Event(...)` object holding metadata: priority, the label
   name, gates (conditions), dynamic values (selectors), image patterns, thumbnail.
   It is registered into a pool.
2. **The scene label** — `label <event_name>(**kwargs):` — the Ren'Py scene that
   plays: images, dialogue, choices, stat changes.

The definition's `event` string is the label the engine `call`s. Keep them in sync.

---

## 3. EventStorage — pools, locations, priorities

`EventStorage(name, location, *options, fallback=None, fallback_text="…")` is a pool.

- **`name`** — the pool id (often the action: `"look_around"`, `"order_food"`).
- **`location`** — the building/screen the pool belongs to (`"cafeteria"`).
- **`fallback`** — an `Event` run when nothing is available; **`fallback_text`** is
  the "nothing to do" line.
- Internally holds three priority buckets (`1`, `2`, `3`).

A building typically builds a dict of action-pools and a "general" pool:

```python
cafeteria_events = {}
add_storage(cafeteria_events, EventStorage("look_around", "cafeteria", fallback_text="Nothing to see here."))
add_storage(cafeteria_events, EventStorage("order_food",  "cafeteria", fallback_text="I'm not hungry."))

cafeteria_general_event = EventStorage("cafeteria_general", "cafeteria", fallback=Event(2, "cafeteria.after_general_check"))
register_highlighting(cafeteria_general_event)   # so the map can show an available-event highlight
```

`register_highlighting(*storages)` opts the pool into the map highlight system.
`add_storage(dict, storage)` indexes a pool by its name into a dict.

---

## 4. The Event definition

```python
Event(select_type, event, *conditions_selectors_options_patterns,
      thumbnail="", register_self=True, override_intro=False, override_location=None)
```

- **`select_type`** — the priority (1/2/3, see §5).
- **`event`** — the scene label name (a string; a list is allowed for multi-label
  composites).
- **`*args`** — a **mixed list** of `Condition` (gates), `Selector` (dynamic values),
  `Option` (behavior), and `Pattern` (image patterns), in any order (see §6).
- **`thumbnail`** — journal/menu thumbnail path.
- **`register_self`** — auto-register into the global event register (leave `True`
  so seen-tracking and replay find it).
- **`override_intro`** — ignore the intro gate.
- **`override_location`** — force the event's location.

---

## 5. Priorities

`select_type` / priority controls selection among *available* events in a pool:

| Priority | Behavior |
|----------|----------|
| **1** | highest — the first available `1` runs and **blocks** all others (story beats, forced events) |
| **2** | all available `2`s run in sequence |
| **3** | one is chosen **at random** among available `3`s (the sandbox default) |

Most ambient building events are priority `3`. A gated story event that must
interrupt is priority `1`.

---

## 6. The mixed argument list

After the label name, an event takes any mix of:

- **Conditions** — gates; the event is available only when *all* are fulfilled.
  Compose with `AND`/`OR`/`NOT` (see the Conditions guide). Common:
  `TimeCondition(daytime="d")`, `LevelCondition("1-6", "school")`,
  `ProgressCondition("unlock_cafeteria", "2")`, `NOT(...)`.
- **Selectors** — dynamic values rolled when the event runs, exposed as `<key>`
  kwargs (see the Selectors guide). Common: `RandomListSelector`, `LevelSelector`,
  `TimeSelector`, `ConditionSelector`. Selectors can be weighted and conditional:
  `RandomListSelector('topic', (0.7, 'apron'), (0.2, 'breasts'), 'nude')`.
- **Options** — behavior flags (`NoHighlightOption`, `ForceHighlightOption`,
  `PriorityOption`, `ReplayCategoryOption`, …); see the
  [Options](Options) guide.
- **Patterns** — mod-redirected image patterns (see §7).

This is why an event definition reads as a flat list — conditions, selectors and
patterns are all just elements the constructor sorts by type.

---

## 7. Images: Patterns & backgrounds

**`Pattern(key, path, *alternative_keys)`** declares a named image pattern for the
event. The `path` contains `<placeholder>`s filled from selectors / built-in keys
(`<step>`, `<school_level>`, `<variant>`, `<nude>`, and any selector key):

```python
Pattern("main", "images/events/cafeteria/cafeteria_event_2/cafeteria_event_2 <girl_name> <topic> <level> <step>.webp", "level")
```

`Pattern` is **mod-aware**: constructed while `set_current_mod` points at a mod, its
path is prefixed with the mod folder (base = no prefix). Show a pattern in the scene
with `show_pattern("main", **kwargs)`.

**Backgrounds** use `BGStorage(default, *BGImage(...))`, each `BGImage(path,
weight, *conditions)` chosen by its conditions:

```python
cafeteria_bg_images = BGStorage("images/background/cafeteria/c.webp",
    BGImage("images/background/cafeteria/<school_level> <variant> <nude>.webp", 1,
        OR(TimeCondition(daytime='3,6', weekday='d'), TimeCondition(daytime='d', weekday='w'))))
```

---

## 8. Registering events

Add event objects to a pool bucket by priority (the pool reads the event's
`select_type`):

```python
cafeteria_events["order_food"].add_event(
    cafeteria_event_1_event,
    cafeteria_event_2_event,
)
cafeteria_general_event.add_event(cafeteria_construction_event)
```

Do this in an `init python` block (with `set_current_mod('base')` at the top).
Building definitions and their events are loaded at init time; story events are
often defined at a later `init` level so they can reference already-built pools.

---

## 9. The scene label

The scene is an ordinary Ren'Py label named exactly like the event:

```python
label cafeteria_event_1(**kwargs):
    $ begin_event(**kwargs)
    # show images (show_pattern / scene), dialogue, menus …
    menu:
        "Encourage her.":
            call change_stats_with_modifier('cafeteria', happiness=MEDIUM) from _e1
        "Stay quiet.":
            call change_stats_with_modifier('cafeteria', happiness=DEC_SMALL) from _e2
    $ end_event('new_daytime', **kwargs)
```

- **`$ begin_event(**kwargs)`** at the top — after any pre-scene choices. It blocks
  rollback (locking in rolled selector values and choices), marks the event seen, and
  starts gallery tracking. Pass `no_gallery=True` in kwargs to skip gallery
  registration.
- **Body** — show the pattern images, run dialogue, offer `menu:` choices. Branch
  with `.`-prefixed sub-labels (`label .peek_1(**kwargs):`).
- **`$ end_event(return_type, **kwargs)`** at the end — returns to the map or a new
  daytime (`"new_daytime"`), or to the journal in replay. This is also where the
  situation manager ticks (teasers, thresholds, passives, resolutions) and progress
  blocks clear.

Because `begin_event`/`end_event` bracket every scene, the surrounding systems
(seen-tracking, gallery, situations) hook in automatically — always use them.

---

## 10. Changing stats in an event

Events change stats through the **modifier** path, not raw setters, so global
modifiers apply:

```python
call change_stats_with_modifier('cafeteria', happiness=SMALL, inhibition=DEC_SMALL) from _e3
```

- The first argument is the **modifier collection/context** (often the location or
  subject, e.g. `'cafeteria'`, `'pe'`) — it selects which `default`-collection
  modifiers transform the change (see the Modifiers guide).
- Amounts are named constants — `TINY`, `SMALL`, `MEDIUM`, `LARGE`, and their `DEC_`
  decrement forms (`DEC_TINY`, `DEC_SMALL`, …). Prefer these over magic numbers for
  consistent balancing.
- These are **school** stat changes. They also auto-drift any active situation whose
  `stat_weights` include the changed stats (Situations guide §3b) — and a situation
  bar can be pushed directly with the same call using a `situation:<key>:<bar>` key.

For character stats or one-off effects, use the [Effects](Effects)
(`StatEffect`, `MoneyEffect`, …).

---

## 11. Fragments, composites & selects

Beyond the plain `Event`, three subclasses cover reuse and structure:

| Type | Purpose |
|------|---------|
| `EventFragment(select_type, event, *conditions, thumbnail="")` | a reusable scene fragment, held in a `FragmentStorage("name")` (location `"fragment"`) and pulled into other events — good for shared beats |
| `EventComposite(...)` | an event that chains several sub-events/labels together |
| `EventSelect(priority, event, text, event_list, *conditions, thumbnail="", override_menu_exit="map_entry", fallback=None, person=None)` | presents a **menu** that routes to one of several pools |

`FragmentStorage(name, *options)` is an `EventStorage` fixed to the `"fragment"`
location. `TempEventStorage` holds temporary, time-triggered events (added/removed
via `AddTempTimeEventEffect` / `RemoveTempTimeEventEffect`). Reach for these once a
plain pooled `Event` isn't enough; the flat `Event` covers the common case.

---

## 12. Seen-tracking, gallery & replay

`begin_event` records the event as **seen** (`set_event_seen`) and — outside replay
— starts a `Gallery_Manager` that captures the rolled values/decisions so the scene
can be **replayed** from the journal gallery. Consequences for authors:

- Query seen state with `EventSeenCondition(True, "event_name")` /
  `get_event_seen(...)` — this is how later content reacts to what the player saw.
- Conditions/effects short-circuit in replay (`in_replay` / gallery): conditions
  return `True`, so replays always play through. Design scenes to be replay-safe.
- Version replays with `begin_event(version="2", **kwargs)` when a scene's structure
  changes, so stale galleries are invalidated.

---

## 13. Injected situation events

An event that should appear **only while a situation is active** (and its bar is in
range) is gated with situation pool conditions and hung in a building pool:

```python
Event(3, "cafeteria_delivery_crisis",
    SituationPoolCondition("cafeteria_crisis", "cafeteria_look_around_delivery"),
    ...)
```

Declare the matching `SituationPool("cafeteria_look_around_delivery", min, max)` on
the situation. While active and in range, the event joins the pool; when the
situation resolves, it drops out. This is how situations temporarily enlarge the
sandbox — see the Situations guide (§4 event pools, §7 injected events).

---

## 14. Modding events

Events are fully moddable. In your mod file:

```python
init 1 python:
    set_current_mod('my_mod')          # marks images/patterns as belonging to your mod
    my_event = Event(3, "mymod_scene", TimeCondition(daytime="d"),
        Pattern("main", "images/events/mymod_scene/<step>.webp"))
    cafeteria_events["look_around"].add_event(my_event)   # extend a base pool …
```

- `set_current_mod(key)` at the top makes `Pattern` (and other image paths) resolve
  into your mod folder — write plain paths relative to your mod root.
- You can add events to **base pools** or your own, and your events can gate on base
  state (and vice versa) — coupling is only through keys and conditions.
- `change_mod_event_count` / the mod list track your event contributions.

---

## 15. Conventions

- **Definition name = label name.** Keep the `Event(...)` string and the `label`
  identical; a mismatch means "event available, label missing" (a crash on call).
- **Bracket every scene** with `begin_event` / `end_event` — never hand-roll the
  seen/gallery/situation hooks.
- **Gate with conditions, vary with selectors.** Don't hard-code the character,
  time, or variant — select them, and reference `<key>` in the pattern.
- **Use the amount constants** (`TINY`…`LARGE`, `DEC_*`) and the modifier path
  (`change_stats_with_modifier`) for stat changes, not raw numbers/setters.
- **Priority intent:** `3` for ambient sandbox, `2` for "always run" beats, `1` for
  blocking story interrupts.
- **Set the mod context** (`set_current_mod`) before building events/patterns so
  images redirect correctly.
- **Replay-safe scenes** — remember conditions pass in replay; don't rely on a gate
  to skip scene-critical code.

---

## 16. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| "Nothing to do here" when you expect an event | No event's conditions pass, or none registered in that pool | Check the gates (time/level/progress); confirm `add_event` into the right pool. |
| Crash when the event fires | The `label` name doesn't match the `Event` string, or the label is missing | Make them identical; define the label. |
| Image shows a literal `<key>` | The selector isn't on the event, or the key differs | Add the selector; match the key in the `Pattern`. |
| Mod images not found | `set_current_mod` not set before the `Pattern`/event was built | Set the mod context at the top of the `init` block. |
| A story event won't interrupt | It's priority 3 (random) not 1 (blocking) | Use `select_type=1`. |
| Stat change feels wrong / ignores balancing | Raw numbers or wrong collection | Use the amount constants and the correct `change_stats_with_modifier` collection. |
| Situation event never appears | Missing/incorrect `SituationPoolCondition` or the pool range excludes the current bar | Match the pool key and the `SituationPool` range on the situation. |

---

## 17. Reference tables

### Core classes
`EventStorage(name, location, *options, fallback=None, fallback_text="…")` ·
`Event(select_type, event, *conditions|selectors|options|patterns, thumbnail="", register_self=True, override_intro=False, override_location=None)` ·
`FragmentStorage(name, *options)` · `TempEventStorage(...)` ·
`EventComposite(...)` · `EventSelect(...)` · `EventFragment(...)`.

### Priorities
`1` blocking (first available runs, blocks rest) · `2` all run in sequence ·
`3` one random.

### Scene label
`label <event>(**kwargs):` → `$ begin_event(**kwargs)` … `$ end_event('new_daytime', **kwargs)`.
Stat changes: `call change_stats_with_modifier('<collection>', stat=AMOUNT, …)`.

### Helpers
`add_storage(dict, storage)` · `register_highlighting(*storages)` ·
`add_event(*events)` · `show_pattern(key, **kwargs)` · `set_event_seen` /
`get_event_seen` / `EventSeenCondition`.

### Amount constants
`TINY` · `SMALL` · `MEDIUM` · `LARGE` (and `DEC_TINY` … `DEC_LARGE` for decrements).

### Related files
- `game/scripts/event.rpy` — `Event`, `EventStorage`, `begin_event`/`end_event`, fragments/composites
- `game/scripts/buildings/*.rpy` — real event pools & definitions (e.g. `cafeteria.rpy`)
- `game/scripts/events/*.rpy` — story event scene labels
- [Conditions](Conditions) · [Selectors](Selectors) · [Effects](Effects) · [Modifiers](Modifiers)
- [Building Situations](Building-Situations) — pools & injected events
