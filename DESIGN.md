---
title: The Blood Mill
version: 0.2
status: drafting
created: 2026-11-25
updated: 2026-11-25
description: Ritual-duel card game. Destroy the enemy library to win. Creatures, blood, sacrifice, persistent effects. Two modes: roguelite single-player (shrine deckcare) + head-to-head multiplayer (shared unlock pool). Desktop + mobile portrait.
---

# The Blood Mill — Design Document

**Version:** 0.2 · **Status:** Drafting · **Created:** 2026-11-25 · **Updated:** 2026-11-25
**Project root:** `project-adelaide` · **Tech:** Go / Ebitengine (per `IDEA.md`)

---

## 1. Overview

**The Blood Mill** is a two-player (and single-player roguelite) card duel focused on battling small groups of creatures. The twist: *damage* is expressed as cards milled from the opponent's library, and the opponent is defeated when their library reaches **0 cards**. The game bends on **sacrifice** (paying a card away to gain **Blood**, a second resource) and **persistent effects** that do the heavy lifting rather than combat math.

### Guiding principles
1. **Mill, don't deal** — power from reducing the library, not a life total.
2. **Sacrifice is the engine** — destruction pays for offense and effects.
3. **Persistence does the heavy lifting** — wins/losses decided by board effects.
4. **Small battlefield** — 5 slots; every creature committed with intent.

### Resource tracks (two currencies, separate plays)
| Currency | Role | Visible in |
|---|---|---|
| **Blood** | In-match power: sacrifice, blood-cost creatures, blood-combat, blood-burn spells. | Combat only |
| **Omen** | Out-of-battle upkeep: Library updates, graveyard research, pool expansion, Favor/Curse rerolls. | Hub / Shrine / menu |

---

## 2. Core Loop

```
Setup (draft Library + Favor/Curse) → Battle (combat loop) → Shrine (Hub: library update) → next Battle
```

- Each **Battle** is a 1v1 combat (frozen Library).
- Between Battles lie **Shrines** (narrative Hub screens) where the player tends to the Library.
- After a **story** gauntlet, the player carries "discovered cards" into the multiplayer unlock pool.

---

## 3. Setting & Lore

### The altar
Two cultists — the Players — are bound to a perpetual ritual duel on the altar. Each carries a **library** (their grimoire of world-pages) and summons **creatures** from it as faith-children, avatars of their belief.

### Between rooms: the Shrine
Each room you clear opens onto a **Shrine** — a narrative threshold. Here you:
- **Take Omen** from the cleared room;
- **Research the Graveyard**;
- **Update the Library** (scrap to refresh, draw replacements, pay Omen);
- **Reroll your Favor/Curse**.

### The duel
One attacks, one defends. The first to reduce the other's library to zero wins and rewrites the world in their own image.

### The four voices (mana)
| Color | Voice | Theme | What it powers |
|---|---|---|---|
| Fury | Heat / impulse / blood | Fire, blood, violence | Damage, sacrifice-boost, disrupt |
| Arcane | Mercy / control / light | Magic, healing, will | Healing, buffs, endurance, draw |
| Void | Abyss / death / erasure | Cold, ritual, nothingness | Mills, graveyards, death-effects |
| Spirit | Growth / life / field | Nature, vitality, summoning | Creatures, life, wards, reanimation |

---

## 4. Resources & Economy

### Blood (in-match power currency)
- Gain Blood from **sacrifice** (1 Blood per card tier) and certain cards.
- Spent on: blood-cost creatures, blood-boosted spells, blood-combat bonuses.
- **Not available in the Hub** — blood is earned and spent in combat.

### Omen (out-of-battle upkeep currency)
- **Earn:** 2 Omen at the end of each cleared room, **+1 Omen per card milled** that room.
- **Spent:** Library updates, graveyard research, pool expansion, Favor/Curse rerolls.

### Omen cost scaling (Library update)
- **Cost = 2 Omen + 1 Omen × (cards scrapped).**
- Max scrap = 3 → max cost = 5 Omen. Moderate reform is cheap; wholesale re-forms are expensive.
- **Purpose:** prevents "always rebuilding the perfect deck"; makes churn a deliberate, expensive choice.

---

## 5. Zones

Each player has the same zones.

| Zone | Contents | Purpose |
|------|----------|---------|
| **Library** | Cards you can draw from | Lose condition is reaching 0 here. Frozen during combat; updatable in the Hub. |
| **Graveyard** | Cards you sacrificed, or creatures killed in combat | Resource pool (recycle via Reclamation), source of pledges. |
| **Hand** | Cards ready to play | Main resource on your turn. |
| **Battlefield** | Up to **5 creatures** in Attack or Defense stance | Where combat happens. Frozen during combat. |
| **Blood pool** | In-match power currency | Spend in combat. |
| **Mana pool** | Colored mana (Fury/Arcane/Void/Spirit) | Regenerated each turn (base 2); spent on casting. |

---

## 6. Win & Lose

| Condition | Trigger |
|-----------|---------|
| Lose | Your library reaches **0 cards**. |
| Win | Reduce the opponent's library to **0 cards**. |

- **1 damage = 1 mill** from the target library.
- Mills remove a card from the **top of the library** and **destroy it**.
- Mills can be triggered by: creature attacks (collateral), damage spells, and blood-burn spells.

---

## 7. Modes

### A. Single-player roguelite
- **Concept:** Run a gauntlet of rooms on a recurring "Earth." Each run reshuffles the gauntlet. You earn Omen, clear rooms, and **discover cards**.
- **Each run:**
  1. **Start:** draft your Library from the starter pool (plus unlocked cards from prior runs).
  2. **Run a gauntlet of rooms** (combat). Library frozen.
  3. **At each Shrine** (between rooms): collect Omen, research the Graveyard, update the Library (pay Omen), and optionally discover cards.
  4. **Finish:** when you're fully milled (run ends) or the gauntlet clears.
- **Carry-over:** each run, keep the **unlock pool** and a portion of Omen; optimize for the next run.
- **Failure:** library to 0 → run over; unlocked cards and unspent Omen persist for the next run.

### B. Multiplayer head-to-head
- **Concept:** Two players duel 1v1, modifying decks using the **shared unlock pool** (cards discovered in single-player).
- **Setup:** each player drafts a 40-card Library from unlocked cards, draws a Favor/Curse, starts with a base Omen budget.
- **Match:** standard combat loop (frozen library, stance, mill, blood, persistent effects).
- **Between matches:** at a hub (the "Waystation"/"public forge"), each player may **modify their deck** from unlocked cards (Library update), paying Omen, before the next match.

### C. Interlock (how the two modes share a card pool)
| Facility | Single-player | Multiplayer |
|---|---|---|
| **Unlock pool** | You discover cards each run. | Both players draw from the same pool. |
| **Deck source** | Starter pack + unlocked cards. | Starter pack + unlocked cards. |
| **Upkeep currency** | Omen from cleared rooms. | Omen from a shared match budget. |
| **Favor/Curse** | Redrawn each run. | Drawn independently (or one shared Favor to equalize). |

---

## 8. Turn Structure (combat loop)

```
Start (draw 1 card + base mana) → Main (play/cast/sacrifice) → Stance (Attack/Defense)
→ Combat (frozen library, visual 1v1 battles) → End (grind casualties → graveyard; the mill)
→ Shrine/Hub (library update: scrap ≤3 + draw ≤3, cost Omen)
```

- **During combat:** the Library is frozen. No updates.
- **Shrine/Hub:** a dedicated narrative pause between battles. Library updates take place here.

---

## 9. Combat & Stance System

- Up to **5 creature slots** per player.
- Each creature is declared **Attack** or **Defense** (or neutral, defaulting to Attack).
- Each **Attack** creature fights a **Defense** creature in a 1v1 visual duel.
- **Persistent effects** on either side modify the battle (buffs, curses, wards, unblockable).
- **Outcome:** the loser is killed → graveyard → milled (adds 1 to the opponent's mill); the winner takes collateral damage = the loser's defense (also milled).
- **Unpaired attackers** attack the battlefield wall, breaking through and milling the opponent's library.
- **Unblockable** effects (e.g., `Covenant of Flame`): attacker passes through the defender's defense, deals full power, no block check. High-risk/high-reward.

---

## 10. Sacrifice Engine

- Sacrifice a card → **generate Blood** (1 per card's tier) and **pledge a persistent effect** to your side (e.g., +1/+1 this turn, unblockable this combat, mill N cards next combat).
- Purpose: spend destruction to gain power; the pledge is the "second cost" on top of the card.
- Blood is spent in combat only (fuel for spells, blood-brew creatures, blood-combat boosts).

---

## 11. Card System & Grammar

- **Card types:** Creature, Spell, Enchantment, Artifact.
- **Cost format:** Mana symbols (F Fury, A Arcane, V Void, S Spirit); Blood shown as `B`/`Blood`.
- **Stance:** Attack / Defense / Either (default Attack).
- **Creature fields:** Name, Type, Color(s), Cost, Stance, Power/Defense, Text.

### Starter pack (24 cards)
Organized by family, with design notes. (11 creatures, 9 spells, 3 enchantments, 1 artifact.)

---

## 12. Card Library (Starter Pack)

24 cards. Full text + design notes in §11 (or a companion `cards.md` file).

### A. Blood & Sacrifice Economy
**1. Basilisk** — Creature | 1 Blood | 2/2 | Attack
> Deal 2 damage (mill 2).
> *Opening aggro; teaches the blood-cost economy, but requires you already have Blood.*

**2. Grim Alchemist** — Creature | 1 Void | 1/0 | Either
> Sacrifice: +2 Blood + draw 1.
> *The signature sacrifice card: converts a bled creature into blood and card advantage.*

**3. Blood Vines** — Creature | 1 Spirit | 1/1 | Attack
> Attack: +1 Blood + deal 1 damage.
> *Attack-to-blood loop; a cheap creature that pays for itself through combat.*

**4. Crimson Talisman** — Artifact | 1 Fury | — | Either
> When you sacrifice a creature: +1 Blood.
> *Artifact as a permanent blood source; complements the creature-based blood engine.*

### B. Attack
**5. Volt Stalker** — Creature | 2 Fury | 2/2 | Attack
> Deal 2 damage.
> *Standard strong attacker; the Fury trunk card.*

**6. Sunder** — Creature | 2 Fury | 2/1 | Either
> Sacrifice any creature: deal 2 damage + mill 2.
> *Hard counter and reset tool; sacrifices a creature to shred the opponent's creatures and deck.*

**7. Leeching Werewolf** — Creature | 2 Fury | 2/2 | Attack
> Attack: +1 Blood + deal 2 damage.
> *Blood attacker; turns the opponent's library grinding back onto you.*

**8. Hollow** — Creature | 1 Void + 0 Blood | 1/1 | Attack
> On cast: draw 1. Attack: deal 1 damage.
> *Blood-0 tool; teaches the graveyard/draw engine without forcing a sacrifice.*

### C. Defense
**9. Shield-Born Golem** — Creature | 1 Arcane | 0/2 | Defense
> Blocks 1 attack; on being blocked: +1 defense until end of turn.
> *Pure defense; shows how blocking creates temporary power.*

**10. Aegis Spider** — Creature | 1 Arcane | 1/1 | Defense
> Blocks 1 damage; on blocking: gain 1 Blood.
> *Defense that pays for itself; the defensive-blood nexus.*

**11. Ward of the Ancients** — Creature | 1 Arcane | 0/2 | Defense
> Blocks 1 attack; +1 defense while a card is in hand.
> *Flows with the grind — defense piles up while you hold a hand.*

**12. Everguard** — Creature | 2 Spirit | 0/2 | Defense
> Blocks 1 attack; on blocking: draw 1.
> *Defense + food; the "life" voice turning blocks into cards.*

### D. Graveyard / Draw
**13. The Past** — Spell | 1 Void | — | Either
> Reanimate: from any graveyard, put a creature onto the battlefield.
> *Reanimation; brings back dead creatures into the fight.*

**14. Resonance** — Spell | 1 Void | — | Either
> Draw 2.
> *Card advantage; the Void draw trunk.*

**15. Reclamation** — Spell | 1 Void | — | Either
> Return one creature from your graveyard to your hand.
> *Recycling; keeps graveyard from becoming dead weight.*

### E. Mill & Mortality
**16. Mill the Throne** — Spell | 2 Void | — | Either
> Mill 3 cards from the top of the library.
> *Direct win-condition tool; a 2-looking mill that needs two Void.*

**17. Feed the Mill** — Spell | 1 Fury | — | Either
> Sacrifice 1 creature: opponent mills 2 + gains 1 Blood.
> *Sacrifice to pile damage on the opponent's deck; converts violence into mills.*

**18. Ashfall** — Spell | 2 Fury | — | Either
> Deal 2 damage (mill 2).
> *Generic damage mill; the pure-fire "burn" option.*

**19. Devour** — Spell | 2 Fury + 1 Blood | — | Either
> Sacrifice a creature: deal 3 damage (mill 3) + draw 1.
> *The big one-time; requires building up Fury + Blood to unearth.*

### F. Limited / Momentum
**20. Blessing of Blood** — Spell | 1 Blood + 1 Fury | — | Either
> Your creatures this turn attack first; +1 damage per creature.
> *Ritual blessing; rewards combining blood with the attack stance.*

**21. Whisper of Rust** — Spell | 1 Void | — | Either
> Opponent's creatures: -1 defense this turn (until end of turn).
> *Grind weapon; doesn't directly kill but erodes defense each turn.*

### G. Persistent Effects & Terrain
**22. Covenant of Flame** — Enchantment | 2 Fury | — | Place
> Persist: creatures you control are unblockable.
> *Defense breaker; a strong, limited tool that invalidates the opponent's defense stance.*

**23. Taint of the Grave** — Enchantment | 2 Void | — | Place
> Persist: attacking creature takes 1 damage each turn.
> *Offensive tax; encourages tempering aggression with other cards.*

**24. Weeping Grove** — Enchantment | 2 Spirit | — | Place
> Creatures here gain +1 Blood each (always).
> *Terrain synergy; world-building flavor of a living, blood-drenched place.*

---

## 13. Design Principles & Balance

1. **Two currencies; never interchange.** Blood is in-match combat fuel; Omen is upkeep. Prevents dumping blood to pay for upkeep.
2. **Omen scaling is a churn tax.** Cost = 2 + scrap count keeps re-forming intentional, not habitual.
3. **Unlock pool is the "ranked" card economy.** Single-player grows the pool; multiplayer uses it — a sustainable content loop.
4. **Same card tables, different venues.** Single-player and multiplayer share the starter pack; multiplayer adds unlocked cards. Prevents duplicate content.
5. **Small battlefield = big decisions.** 5 slots; the Stance phase is the turn's central strategic act.
6. **Unblockable is rare.** `Covenant of Flame` is a big hammer — break a defense statement, use it carefully.

---

## 14. UI/UX Layout

### Mobile portrait (main combat screen)
- Top bar: your Blood \| your Mana \| opponent's library count.
- Left column (opponent): Library, Graveyard, active effects (compact).
- Center: Battlefield — the main focus (5 creature slots in a row) + combat overlay. Your hand below as tappable rows.
- Right column (you): mirrored zones.
- **Combat overlay:** full-screen battle panel — two creatures face off, blood/mana spent as a visual flow, battle score resolves with numbers and counter/ward effects, then milling applied.

### The Hub / Shrine (narrative screen between rooms)
- **Top:** room title + "Shrine of [name]."
- **Left:** your Library (scrap targets).
- **Right:** Graveyard.
- **Center:** action panel — **[Update Library]** (scrap ≤3 + draw ≤3), **[Research Graveyard]** (2 Omen), **[Collect Omen]** (2 + milled), **[Buy pack]** (5 Omen), **[Reroll Favor/Curse]**.
- **Bottom:** your Omen balance + pool size.

### Multiplayer head-to-head
- Same combat layout, plus a **head-to-head overlay** showing both players' zones (library count, battlefield, blood) side by side.
- **Between matches:** the Waystation hub — each player manages their deck using unlocked cards and Omen.

### Card look (head toward)
- **Creature cards** bear Power/Defense visibly, plus a stance indicator.
- **Blood** shown as a red/oxblood marker across the top of cards and the blood pool.
- **Mana** shown as color swatches (F/A/V/S) around the mana pool.
- **Enchantments/terrain** rendered as framed overlays on the battlefield (plates, altars, groves).
- **Millet** shown as cards being ground into the mill at the bottom of the screen, stacking as the opponent loses.

---

## 15. Technical Notes & Open Questions

### Tech stack
- Go + **Ebitengine** (from `IDEA.md`).
- Card data parsed from a **simple data file** (JSON or Markdown) — e.g., `cards.json` with one object per card, so the full list can be edited without recompiling.

### Suggested data model (pseudo)
```
Card: { ID, Name, Type, Colors[], Cost[], Stance, Power, Defense, Text, Type, Family, Flags[] }
Player: { Library[], Graveyard[], Hand[], Battlefield[] (up to 5), Blood, Mana[] }
Mode: { type: "roguelite" | "multiplayer", run: number, pool: Card[], unlocked: [] }
```

### Open questions for the playtest
1. **Single-player mercy:** if you're fully milled at the end of a roguelite run, is that a "game over" or a "you're loaned out" (stash cards to the next run)? The latter fits the roguelite better.
2. **Discovery source:** are "discovered cards" tied to room type (e.g., thrashing rooms reveal cards), or random at each shrine?
3. **Multiplayer Favor/Curse:** should both players draw independent Favor/Curse, or share one to equalize?
4. **Omen formula:** `2 + scrap` (as drafted), or a steeper curve? Tune after first playtests.
5. **Estimated roguelite run length:** how many rooms per gauntlet before "clear"? Tune to keep runs tight.

---

## 16. Next Steps

1. **Lock the two currencies** — Blood (in-match) vs Omen (hub upkeep) — and the scaled Library update formula.
2. **Write out the roguelite gauntlet** — room archetypes, shrine placement, how cards are discovered.
3. **Lock the Hub / Shrine UI** — narrative screen, deckcare animations, Omen math.
4. **Prototype the combat overlay** — the visual 1v1 battle (it's the "wow" moment and the most platform-sensitive UI).
5. **Implement the unlock pool** — single-player discovers cards; multiplayer mutates from the same pool.

---

*End of design document v0.2. Single-player roguelite and multiplayer head-to-head now defined; shared unlock pool interlinks them.*
