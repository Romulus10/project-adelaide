# The Blood Mill — Card Data Format

**Version:** 0.2 · **Purpose:** Machine-readable card database so the full card list
can be edited without recompiling the engine (Go/Ebitengine).

This document defines the shape of every card the game knows about: the JSON fields,
their types, constraint rules, and the validation schema. The engine reads this file(s)
at startup and builds zones, mana logic, stance, and combat from it.

---

## 1. Where the data lives

A single file, `cards.json`, holds the entire card database as an array of card objects:

```json
[
  { "id": "basilisk", ... },
  { "id": "grim-alchemist", ... },
  ...
]
```

Each object is one **Card** (defined below). Later, expansion packs can be extra JSON
files than are merged at load (e.g. `expansions/bloodforge.json`), but the *format*
is identical.

---

## 2. Card fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✅ | Unique, kebab-case slug. Used as the card's stable key in code (e.g. `basilisk`). |
| `name` | string | ✅ | Display name shown in the UI and cards. |
| `type` | string | ✅ | One of: `creature`, `spell`, `enchantment`, `artifact`. |
| `colors` | string[] | ❌ | Color identity of the card (see *Colors*). Empty/`[]` = colorless; `["blood"]` = blood-only. |
| `cost` | object | ✅ | Mana and blood cost (see *Cost*). |
| `stance` | string | ❌ | `attack` \| `defense` \| `either`. **Creatures only** (default `attack`; spells/enchantments ignore it). |
| `power` | integer | ❌ | Power stat (creatures only). |
| `defense` | integer | ❌ | Defense stat (creatures only). |
| `text` | string | ✅ | The card's effect text. Markdown-friendly for formatting. |
| `family` | string | ❌ | Mechanic-family tag (helps sorting/drafting). Optional. |
| `flags` | string[] | ❌ | Engine-only metadata (not shown in UI). E.g. `sacrifice-triggered`, `persistent`, `mil`, `unblockable`. |

> **Note on families:** `family` is a *documentation* tag for the designer (e.g.
> `"blood-economy"`), not an engine rule. The engine reads `flags` for mechanics;
> `family` is for human navigation.

### 2.1 `type` constraints

- **Creatures** must have `power` and `defense` (see 2.2).
- **Spells, enchantments, artifacts** must *not* have `power`/`defense`.
  - Spells and enchantments are cast/placed; artifacts are permanent objects.
- Stance applies **only** to creatures.

### 2.2 Creature stats

- `power` / `defense` are **integers ≥ 0** (e.g. `2`, `0`, `1`). A `0` power creature
  is weak; it still exists but does little.
- "1 damage = 1 mill" means creature attack/power is measured in damage to the
  opponent's library when it kills/collaterally damages.

### 2.3 `colors` (color identity)

Colors are **evolving identities**, not costs. Use them for:

- Mana matching (a spell typically wants to be "colored" to be cast cheaply with
  matching mana), and
- Theme/sorting in the UI.

Valid color names: `fury`, `arcane`, `void`, `spirit`. Valid extras for identity:
`blood` (used for blood-only cards, e.g. `basilisk` costs 1 Blood).

### 2.4 `cost`

An object with exactly two keys:

| Key | Type | Description |
|---|---|---|
| `mana` | string[] | List of mana color symbols spent on this card. |
| `blood` | integer | Blood cost. Use `0` or omit when no blood is spent. |

Examples:

```json
{ "mana": ["fury"], "blood": 0 }   // costs 1 Fury
{ "mana": [], "blood": 1 }         // costs 1 Blood (e.g. Basilisk)
{ "mana": ["fury", "arcane"], "blood": 0 }  // 1 Fury + 1 Arcane
```

> Blood is a separate generic resource (not a mana color), so it is stored in its own
> `blood` field — not inside `mana`.

### 2.5 `text` (effect text)

- A Markdown string. Supports **bold**, *italics*, and `inline code` for numbers and
  mechanics (`+1/+1`, `mill 3`, etc.).
- Keep effects **imperative and atomic** (e.g. "Sacrifice: +2 Blood + draw 1."), so the
  engine (or a future AI) can parse incantation later if desired.

### 2.6 `flags` (engine-only metadata)

Internal signals the engine uses to resolve effects. Examples:

| Flag | Meaning |
|---|---|
| `sacrifice-triggered` | Effect fires when a card is sacrificed |
| `persistent` | Persists until removed/end of turn |
| `mil` | Creates mills |
| `unblockable` | Passes through defense |
| `reanimate` | Draws a creature from graveyard |
| `draw` | Adds cards to hand |
| `blood-gain` | Generates blood on trigger |
| `pledge` | Sacrificed card pledges an effect |

Design note: flags are not mass-declared; only put the few the engine actually needs on
each card. Keep the list tight.

---

## 3. Example cards (concrete)

```json
// 1. Basilisk — blood-cost aggro creature
{
  "id": "basilisk",
  "name": "Basilisk",
  "type": "creature",
  "colors": ["blood"],
  "cost": { "mana": [], "blood": 1 },
  "stance": "attack",
  "power": 2,
  "defense": 2,
  "text": "Deal 2 damage (mill 2).",
  "family": "blood-economy",
  "flags": []
}
```

```json
// 2. Grim Alchemist — the signature sacrifice card
{
  "id": "grim-alchemist",
  "name": "Grim Alchemist",
  "type": "creature",
  "colors": ["void"],
  "cost": { "mana": ["void"], "blood": 0 },
  "stance": "either",
  "power": 1,
  "defense": 0,
  "text": "Sacrifice: +2 Blood + draw 1.",
  "family": "sacrifice-engine",
  "flags": ["sacrifice-triggered"]
}
```

```json
// 3. Covenant of Flame — persistent enchantment (defense breaker)
{
  "id": "covenant-of-flame",
  "name": "Covenant of Flame",
  "type": "enchantment",
  "colors": ["fury"],
  "cost": { "mana": ["fury"], "blood": 0 },
  "text": "Persist: creatures you control are unblockable.",
  "family": "persistent-effects",
  "flags": ["persistent"]
}
```

```json
// 4. Mill the Throne — direct win-condition spell
{
  "id": "mill-the-throne",
  "name": "Mill the Throne",
  "type": "spell",
  "colors": ["void"],
  "cost": { "mana": ["void", "void"], "blood": 0 },
  "text": "Mill 3 cards from the top of the library.",
  "family": "mill-tools",
  "flags": ["mil"]
}
```

---

## 4. Validation rules

Every card **must** satisfy:

1. **Unique `id`** across the whole database.
2. **`type` is one of** `creature`, `spell`, `enchantment`, `artifact`.
3. **Blood cost is an integer ≥ 0.**
4. **`mana` entries are valid** colors: `fury`, `arcane`, `void`, `spirit` (no duplicates allowed).
5. **Stance rules:**
   - `stance` present only if `type` is `creature`.
   - Value is one of `attack`, `defense`, `either`.
6. **Creature stats:**
   - `power` and `defense` present and integers ≥ 0 if `type` is `creature`.
   - `power` and `defense` **absent** if `type` is not `creature`.
7. **`text` is non-empty** and a string.
8. **`family`** (if present) is a short, human-readable tag; no engine effect.
9. **ID uniqueness** across the database.

---

## 5. Reference: color + stance codes

| Symbol | Name | Theme | Common use |
|---|---|---|---|
| F / `fury` | Fury | Heat / impulse / blood | Damage, sacrifice-boost, disrupt |
| A / `arcane` | Arcane | Mercy / control | Healing, buffs, endurance, draw |
| V / `void` | Void | Abyss / death | Mills, graveyards, death-effects |
| S / `spirit` | Spirit | Growth / life | Creatures, wards, reanimation |
| `blood` | — | Sacrifice fuel | Blood-only cards, blood costs |

| Stance | Meaning | Creature type |
|---|---|---|
| `attack` | Engages in combat as attacker. | Creature |
| `defense` | Engages as defender; blocks one attack. | Creature |
| `either` | May be declared either way. | Creature (default `attack`) |

---

## 6. Data model (engine view)

```
cards.json
└── Card[]
       ├── id (str)        — stable key
       ├── name (str)
       ├── type (enum)     — creature | spell | enchantment | artifact
       ├── colors (str[])  — fury | arcane | void | spirit | blood
       ├── cost (Cost)
       │     ├── mana (str[]) — fury |
       │     │                    arcane | void | spirit
       │     └── blood (int)  — blood cost
       ├── stance (str)    — attack | defense | either   (creatures)
       ├── power (int)     — creatures
       ├── defense (int)   — creatures
       ├── text (str)      — Markdown effect
       ├── family (str)    — designer tag
       └── flags (str[])   — engine metadata
```

---

## 7. Next steps (after this schema)

1. Write a few more starter cards following this format (fuller starter pack, option 2).
2. Add a JSON validator (or build one) that rejects malformed cards at load time.
3. Build the card-loading routine in Go (parse `cards.json`, populate the card library).

---

*End of card data format spec v0.2.*
