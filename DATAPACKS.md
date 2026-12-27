# ReChimerify Datapacks & Server Administration (0.6.8)

ReChimerify **0.6.8** provides three reloadable datapack registries synchronized automatically to clients on join and `/reload` via zlib-compressed chunked packets (up to `16 MiB` uncompressed / `64 × 256 KiB` compressed chunks per table), plus operator commands, GameRules, per-world server config, and client config.

For a standalone datapack in Minecraft **1.21.1**, place a `pack.mcmeta` (`pack_format: 48`) in `<world>/datapacks/<pack_name>/`:

```json
{
  "pack": {
    "pack_format": 48,
    "description": "ReChimerify custom datapack"
  }
}
```

Apply changes in a running world with `/reload` and verify with `/datapack list enabled`.

---

## 1. Organ Traits (`data/<ns>/rechimerify_traits/*.json`)

Loaded over registered `BaseRace.defaultTraits()` and `RegisterOrganTraitsEvent`. Up to `4096` species entries and up to `32` patch layers per species are supported (`16 MiB` uncompressed chunked sync budget). Files are applied in sorted resource-key order; individual malformed trait files (or files with an invalid `mode`) log an error and are skipped, while table-level publish failures keep the previous table.

### Top-Level Fields

| Field | Required | Description |
|---|---|---|
| `entity_type` | Yes | Namespaced entity ID (e.g. `"minecraft:zombie"`). |
| `mode` | No | `"replace"` (default) overwrites the species entry; `"patch"` appends an additive layer on top of existing traits. |
| `all` | No | `PartTrait` object applied to every part of the species. |
| `roles` | No | Map of `PartRole` (`torso`, `head`, `arm`, `leg`, `wing`, `fin`, `tail`, `tentacle`, `shell`) → `PartTrait`. |
| `parts` | No | Map of exact part ID (max `32` keys, max `64` chars each) → `PartTrait`. |
| `patches` | No | Optional inline array of `0–32` additive layer objects (same `entity_type`, no nested `patches`); ignored when `mode` is `"patch"`. |

### `PartTrait` Fields

| Field | Range / Limits | Description |
|---|---|---|
| `load` | `0.0` – `64.0` (double) | Optional declared base organ load before full-DNA discount and compatibility multiplier. Omit in `patch` to preserve the existing load. |
| `attributes` | 0–16 entries | Array of `{"attribute": "<id>", "amount": <double>, "operation": "<op>"}`. `operation` defaults to `"add_value"` (also accepts `"add_multiplied_base"`, `"add_multiplied_total"`). |
| `abilities` | 0–16 entries | Array of registered `rechimerify:organ_ability` IDs (e.g. `"rechimerify:night_vision"`, `"rechimerify:weak_sunlight"`, or add-on IDs). The alias key `behaviors` is also accepted and unioned (`<= 16` combined entries per layer). |
| `root_scale` | `0.4` – `2.0` (float) | Optional root scale hint reported for an installed root torso/shell. |

**Resolution priority:** For each part, ReChimerify layers `all` → `roles[part.role]` → `parts[part.id]`, followed by any inline `patches` and `"mode": "patch"` files sorted by resource key (applying `all` → `roles` → `parts` within each patch layer). Attributes accumulate, abilities union without duplicates, and the last specified `load` or `root_scale` wins.

### Example (`data/examplepack/rechimerify_traits/zombie.json`)

```json
{
  "mode": "patch",
  "entity_type": "minecraft:zombie",
  "all": {
    "abilities": ["rechimerify:weak_sunlight"]
  },
  "roles": {
    "arm": {
      "abilities": ["rechimerify:night_vision"],
      "attributes": [
        {
          "attribute": "minecraft:generic.attack_damage",
          "amount": 1.0,
          "operation": "add_value"
        }
      ]
    }
  },
  "parts": {
    "left_arm": {
      "load": 2.5,
      "abilities": ["rechimerify:poison_strike"]
    }
  }
}
```

Verify active traits on a wearer with `/rechimerify debug traits @s`.

<details>
<summary>Built-in <code>rechimerify:organ_ability</code> IDs (48 total, <code>AbilityIds</code>)</summary>

- **Flight (3):** `rechimerify:wing_flap`, `rechimerify:wing_flight`, `rechimerify:creative_flight`
- **Movement & terrain (6):** `rechimerify:wall_climb`, `rechimerify:web_immunity`, `rechimerify:glide`, `rechimerify:lava_walk`, `rechimerify:powder_snow_walk`, `rechimerify:berry_bush_immunity`
- **Thermal, breathing & immunities (11):** `rechimerify:fire_immunity`, `rechimerify:freeze_immunity`, `rechimerify:no_fall_damage`, `rechimerify:aquatic_breathing`, `rechimerify:wither_immunity`, `rechimerify:poison_immunity`, `rechimerify:effect_immunity`, `rechimerify:rotten_immunity`, `rechimerify:cactus_immunity`, `rechimerify:hunger_immunity`, `rechimerify:thorns_immunity`
- **Combat defense (6):** `rechimerify:magic_resistance`, `rechimerify:shell_back_resist`, `rechimerify:crouch_shell`, `rechimerify:projectile_deflect`, `rechimerify:shell_projectile_block`, `rechimerify:wither_shield`
- **Combat offense & retaliation (11):** `rechimerify:poison_strike`, `rechimerify:fire_strike`, `rechimerify:golem_knockup`, `rechimerify:wither_strike`, `rechimerify:hunger_strike`, `rechimerify:frost_strike`, `rechimerify:thorns`, `rechimerify:poison_thorns`, `rechimerify:nocturnal_predator`, `rechimerify:aquatic_predator`, `rechimerify:ambush_strike`
- **Senses & regeneration (4):** `rechimerify:night_vision`, `rechimerify:vibration_sense`, `rechimerify:natural_regen`, `rechimerify:bioluminescence`
- **AI presence (4):** `rechimerify:feline_presence`, `rechimerify:canine_presence`, `rechimerify:arachnid_repel`, `rechimerify:ender_stare_immunity`
- **Weaknesses (3):** `rechimerify:weak_sunlight`, `rechimerify:weak_water`, `rechimerify:heavy_sinker`

</details>

---

## 2. Adaptation Sources (`data/<ns>/rechimerify_adaptations/*.json`)

Loaded atomically over `DonorRace.adaptationGrants()` and `RegisterAdaptationSourcesEvent` in sorted resource-path order. Entity-type tags expand into concrete species when NeoForge fires `TagsUpdatedEvent` (`SERVER_DATA_LOAD`). Table limits: up to `1024` adaptations, `256` normalized entries per rule, and `4096` distinct source species per rule (`16 MiB` uncompressed chunked sync budget). If any file is invalid or references an unknown adaptation or entity type, the entire reload safely keeps the previous table.

### Fields

| Field | Required | Description |
|---|---|---|
| `adaptation` | Yes | Registered `rechimerify:adaptation` ID. Built-ins: `rechimerify:extra_back_sockets`, `rechimerify:hand_digestion`, `rechimerify:rapid_morph`, `rechimerify:efficient_upkeep`, `rechimerify:universal_connectors`, `rechimerify:extended_scaling`. |
| `mode` | No | `"patch"` (default) appends alternative sources; `"replace"` clears prior sources first. |
| `sources` | Yes | Array of alternative unlock rules (satisfying **any** entry unlocks the adaptation). |

Each entry in `sources` specifies **exactly one** of:
- `entity_type`: single entity ID (e.g. `"minecraft:slime"`). `required_species` must be `1` (or omitted).
- `entity_tag`: `EntityType` tag ID without `#` (e.g. `"minecraft:raiders"`).
- `threshold` *(optional, default `"full"`)*: `"basic"` (`25%`), `"advanced"` (`50%`), or `"full"` (`100%`). `"none"` is rejected.
- `required_species` *(optional, default `1`)*: integer in `1–4096`; for `entity_tag`, requires that many distinct species from the tag to reach `threshold`.

### Example (`data/examplepack/rechimerify_adaptations/hand_digestion.json`)

```json
{
  "adaptation": "rechimerify:hand_digestion",
  "mode": "patch",
  "sources": [
    {
      "entity_type": "minecraft:magma_cube",
      "threshold": "advanced"
    },
    {
      "entity_tag": "minecraft:raiders",
      "threshold": "full",
      "required_species": 2
    }
  ]
}
```

---

## 3. DNA Library Milestones (`data/<ns>/rechimerify_milestones/*.json`)

Loaded atomically over the `rechimerify:library_milestone` registry (`21` built-in milestones across 3 tiers) and `RegisterLibraryMilestonesEvent` in sorted resource-path order. Up to `2048` milestones total, `32` modifiers per milestone, and composite condition nesting depth up to `8` (`16 MiB` uncompressed chunked sync budget). If any file is invalid, references an unknown `ProgressionStat`, or pairs a modifier with an incompatible stat value type, the entire reload safely keeps the previous table.

### Top-Level Fields

| Field | Required | Description |
|---|---|---|
| `id` | No | Target milestone ID. Defaults to the file's resource ID (`<ns>:<path>`). |
| `mode` | No | `"patch"` (default: create new or append modifiers / update fields on existing), `"replace"` (define/overwrite completely; requires `condition`), or `"remove"` (delete milestone `id`). |
| `replace_all` | No | Boolean (default `false`; only valid with `mode: "replace"`). Clears all prior milestones before adding this entry. |
| `sort_order` | No | Integer display/evaluation order (defaults to existing order on `patch`, or `1000` for new/replaced entries). |
| `condition` | Conditional | Required for `replace` and new `patch` milestones; optional when patching an existing milestone; ignored when `mode` is `"remove"`. |
| `modifiers` | No | Array of `ProgressionModifier` objects (0–32). Appended to existing modifiers on `patch`; ignored when `mode` is `"remove"`. |

### Supported `condition` Types (`LibraryCondition`)

| `type` | Tier | Fields |
|---|---|---|
| `points_at_least` | 1 | `points` (integer `>= 0`) |
| `species_study` | 2 | `species` (entity ID), `tier` (`"basic"`, `"advanced"`, or `"full"`, default `"full"`; `"none"` rejected) |
| `species_tag_completed` | 2 | `tag` (`RaceTags` ID; requires every qualifying catalog donor carrying that tag to reach `100%` mastery; `false` if empty), optional `scope` (`"global_catalog"` / `"global"` default, `"core_catalog"` / `"core"`, or `"namespace"`), `namespace` (required valid namespace when `scope` is `"namespace"`). Built-in category milestones (`rechimerify:category_*` for tags `rechimerify:aquatic`, `rechimerify:nether`, `rechimerify:end`, `rechimerify:passive`, `rechimerify:hostile`, `rechimerify:boss`) use `core_catalog` scope. |
| `completion_ratio` | 3 | `scope` (`"core_catalog"` / `"core"` default, `"global_catalog"` / `"global"`, or `"namespace"`), `namespace` (required valid namespace when `scope` is `"namespace"`), `threshold` (double in `(0.0, 1.0]`) |
| `all_of` | Composite | `conditions`: array of 1–32 child conditions (all must match) |
| `any_of` | Composite | `conditions`: array of 1–32 child conditions (any may match) |

### Supported `modifiers` Operations (`ProgressionModifier`)

| `op` | Fields | Compatible `ProgressionStat` Types |
|---|---|---|
| `add` | `stat`, `amount` (double) | `Double`, `Integer` |
| `multiply` | `stat`, `factor` (double) | `Double`, `Integer` |
| `set_boolean` | `stat`, `value` (boolean) | `Boolean` |
| `expand_scale` | `stat`, `min_scale` (float), `max_scale` (float) | `ScaleBounds` (`0 < min_scale <= max_scale`) |
| `override` | `stat`, `value` (number, boolean, or `{"min_scale", "max_scale"}`) | Must match target stat's value type |

**Aggregation order:** Numeric stats sum all `add` modifiers first, multiply all `multiply` factors next, apply any `override` last, and clamp to the stat's allowed range; booleans OR `set_boolean` flags before `override`; `ScaleBounds` widens with `expand_scale` before `override`.

**Built-in `ProgressionStat` IDs & Caps:**
- `rechimerify:max_biomass` (`Double`, base `100.0`, clamp `>= 0.0`; smooth Library points curve adds up to `+1000` at `600` points)
- `rechimerify:max_complexity` (`Double`, base `16.0`, clamp `>= 1.0`; smooth Library points curve adds up to `+84` at `680` points)
- `rechimerify:digestion_slots` (`Integer`, base `3`, clamp `>= 1`; built-in milestones reach `6`; total stomach queue cap `64`)
- `rechimerify:preset_slots` (`Integer`, base `1`, clamp `>= 0`; built-in milestones reach `5`; engine form-slot cap `5`)
- `rechimerify:active_skill_slots` (`Integer`, base `1`, clamp `>= 0`; built-in milestones reach `3`; engine quick-key cap `3` for `Z / X / C`, independent of a race's dedicated signature skill)
- `rechimerify:morph_cooldown_ticks` (`Integer`, base `50`, clamp `>= 0`)
- `rechimerify:upkeep_discount_percent` (`Double`, base `0.0`, clamp `0.0–90.0`)
- `rechimerify:scale_limits` (`ScaleBounds`, default `[0.10, 2.00]`; *Elastic Frame* expands to `[0.05, 2.50]`; any expansion beyond default also unlocks torso scaling)
- `rechimerify:extra_back_sockets` (`Integer`, base `0`, clamp `>= 0`)
- `rechimerify:universal_connectors` (`Boolean`, default `false`)
- `rechimerify:hand_digestion` (`Boolean`, default `false`)

Global DNA Library storage holds up to `4096` mastered/archived variants (`GenomeProgression.MASTERY_LIMIT`).

<details>
<summary>Built-in <code>rechimerify:library_milestone</code> IDs (21 total)</summary>

- **Tier 1 — Points (11):** `rechimerify:preset_slots_2` (`6`), `rechimerify:ability_slots_2` (`10`), `rechimerify:digestion_slots_4` (`12`), `rechimerify:preset_slots_3` (`24`), `rechimerify:ability_slots_3` (`50`), `rechimerify:preset_slots_4` (`72`), `rechimerify:digestion_slots_5` (`80`), `rechimerify:preset_slots_5` (`160`), `rechimerify:digestion_slots_6` (`240`), `rechimerify:biomass_capacity_cap` (`600`), `rechimerify:complexity_limit_cap` (`680`)
- **Tier 2 — Category tags (`core_catalog`, 6):** `rechimerify:category_aquatic`, `rechimerify:category_nether`, `rechimerify:category_end`, `rechimerify:category_passive`, `rechimerify:category_hostile`, `rechimerify:category_boss`
- **Tier 3 — Core catalog completion (4):** `rechimerify:core_completion_25`, `rechimerify:core_completion_50`, `rechimerify:core_completion_75`, `rechimerify:core_completion_100`

</details>

<details>
<summary>Built-in <code>RaceTags</code> (38) and <code>SpeciesClass</code> rarities (5)</summary>

- **`RaceTags` (`rechimerify:*`):** `player`, `humanoid`, `chimera_host`, `construct`, `non_donor`, `non_combat_target`, `boss`, `end`, `ender`, `aerial`, `hostile`, `passive`, `aquatic`, `fish`, `nether`, `fire`, `undead`, `skeleton`, `slime`, `arachnid`, `arthropod`, `venom`, `thorns`, `shelled`, `tentacled`, `explosive`, `spring`, `heavy`, `sonic`, `sculk`, `breath`, `feline`, `canine`, `equine`, `villager`, `illager`, `unspawnable`, `stage_1_kit`.
- **`SpeciesClass` rarities:** `common` (weight `1`, `10 s`, `25%` DNA), `rare` (weight `2`, `20 s`, `25%` DNA), `epic` (weight `4`, `20 s`, `34%` DNA), `legendary` (weight `8`, `45 s`, `100%` DNA), `mythic` (add-ons; weight `12`, `45 s`, `100%` DNA).

</details>

### Example (`data/examplepack/rechimerify_milestones/nether_mastery_bonus.json`)

```json
{
  "id": "examplepack:nether_mastery_bonus",
  "mode": "replace",
  "sort_order": 260,
  "condition": {
    "type": "all_of",
    "conditions": [
      { "type": "points_at_least", "points": 120 },
      { "type": "species_tag_completed", "tag": "rechimerify:nether" }
    ]
  },
  "modifiers": [
    { "stat": "rechimerify:max_biomass", "op": "add", "amount": 75.0 },
    { "stat": "rechimerify:upkeep_discount_percent", "op": "add", "amount": 5.0 }
  ]
}
```

Inspect active milestones and stat totals in-game with `/rechimerify milestones list @s` and `/rechimerify milestones stats @s`.

---

## 4. Server Administration & Configuration

### Commands (`/rechimerify`)

Commands are organized into **6 domains** (`reset`, `race`, `skill`, `dna`, `milestones`, `debug`). All mutating operator commands accept multi-target selectors (`<targets>`: player selectors for player-only operations, entity selectors for `race set` and `debug anatomy reset`). Static arguments (`<race_id>`, `<skill_id>`, `<entity>` donor) are validated before iterating targets: a single target preserves detailed personal messages and `1`/`0` return values, whereas multiple targets print a summary and return the affected target count (`0` if none were affected). Read-only commands (`race get`, `skill list`, `milestones list|stats`, `debug traits`, `debug [anatomy] inspect`), low-level anatomy edits (`debug [anatomy] install|replace|remove|restore|fit`), and self-only `race select` remain single-target.

| Command | Permission | Effect |
|---|---|---|
| `/rechimerify reset [<targets>]` | Level 2 | Full reset: returns targeted players to `NullRace`, wipes all progression (DNA library, adaptations, milestones, biomass, digestion queue, skill mastery, external skill grants, cooldowns, active statuses, metabolism, saved presets, bindings, and live anatomy), and re-runs the mandatory race selection prompt (defaults to self). If `RaceChangeEvent.Pre` cancels or substitutes a non-null race for a player, their progression is left intact. |
| `/rechimerify race get [<target>]` | Level 2 | Displays the living target's origin race name and registry ID (defaults to self). |
| `/rechimerify race set <targets> <race_id>` | Level 2 | Assigns a compatible race to living entities (`PlayableRace` for players, non-playable/non-null for mobs; incompatible or non-living targets are skipped in multi-target calls). Honors `RaceChangeEvent.Pre` cancellation (fails cleanly without mutating state) and target substitution (reports the actually applied race on single target). For players, stored DNA, skills, and saved presets are frozen/preserved across race switches. |
| `/rechimerify race reset [<targets>]` | Level 2 | Clears origin race to `NullRace`, wipes all stored progression (same cleanup as `/rechimerify reset`), and re-runs the race selection prompt (defaults to self). If `RaceChangeEvent.Pre` cancels or substitutes a non-null race for a player, their progression is left intact. |
| `/rechimerify race select` | Level 2, or all players if `allowRaceReselectCommand = true` | Reopens race selection for the invoking player if unassigned, or anytime when reselect is enabled in config. Uses persisted deferred progression reset (`pendingReselectOrigin` under `SCHEMA_VERSION = 6`, surviving relog, server restart, and death, and also honored by `rechimerifyAutoDefaultRace` / `rechimerifyAutoHumanRace` on login/respawn): choosing the **same** origin race preserves stored progression, while confirming a **different** race clears previous progression transactionally right before the new race's `onAssigned` hook runs (preserving starter skills/statuses granted by the new race, and rolling back atomically if `onAssigned` throws). |
| `/rechimerify skill grant <targets> <skill_id\|all>` | Level 2 | Externally grants a registered skill (`GrantSource.EXTERNAL`)—or `all` eligible skills in one batched sync—when a player's race has `SkillSlotsCapability` supporting `GrantSource.EXTERNAL`. `all` skips the race's current `signatureSkillId()` as well as `rechimerify:devour_bite`, `rechimerify:wing_flap`, and `rechimerify:wing_glide` (single `<skill_id>` can still grant any registered skill). |
| `/rechimerify skill revoke <targets> <skill_id\|all>` | Level 2 | Revokes a single `GrantSource.EXTERNAL` skill grant—or `all` external grants in one batched sync. For every skill no longer unlocked by any remaining source (such as DNA or race signature), performs unified cleanup: stops active holds, clears skill-bound statuses, and prunes bindings across base and all saved presets (including inactive ones) in a single write. |
| `/rechimerify skill mastery <targets> <skill_id\|all> <points\|max>` | Level 2 | Sets mastery points clamped to `[0, skill.masteryTarget()]` (or `max` = `skill.masteryTarget()`, e.g. `10,000` for `devour_bite`, `2,000` for regular skills) for one unlocked/signature skill or all unlocked trackable skills in a single owner sync. Setting `0` clears `masteryPoints`, `unavailableMastery`, and `grantedOverrides`; locked skills fail on single target (skipped in multi-target); races unable to track mastery fail with `unavailable`. |
| `/rechimerify skill list [<player>]` | Level 2 | Lists all unlocked/available skills for the player (defaults to self) with grant provenance (`Signature`, `DNA`, `External`, `Adaptation`, `Intrinsic`) and mastery %. |
| `/rechimerify dna grant <targets> all` | Level 2 | Grants 100% DNA across catalog variants (up to the `4096`-variant storage limit) and refills biomass. Fails with `unavailable` (or skips in multi-target) if a player cannot act or their race lacks `DnaLibraryCapability`. |
| `/rechimerify dna grant <targets> stage1` | Level 2 | Grants 4 samples for every species tagged `rechimerify:stage_1_kit` (`15` built-in starter species). Fails with `unavailable` (or skips in multi-target) if a player cannot act or their race lacks `DnaLibraryCapability`. |
| `/rechimerify dna grant <targets> <entity> [<samples>]` | Level 2 | Grants `1–64` samples (default `2`) for the species' representative variant. On single target, distinguishes `unavailable` (player cannot act or lacks `DnaLibraryCapability`) from `already_mastered` (species is already at 100% DNA). |
| `/rechimerify dna reset <targets> [all]` | Level 2 | Resets DNA, digestion, mastery, external skill grants, cooldowns, active statuses, skill storage, metabolism, presets, and bindings, returning to native body with `100` biomass while **preserving each player's origin race**. |
| `/rechimerify dna reset <targets> <entity>` | Level 2 | Forgets all variants, mastery, cooldowns, and DNA-only skills of one donor species and deletes presets that depend on it or become invalid (preserves origin race). Multi-source protected: skills still unlocked via `GrantSource.EXTERNAL`, alternative `UnlockCondition` branches (such as `AnyOf`), or the race's `signatureSkillId()` are preserved, and affected held skills are stopped before cooldowns are cleared. |
| `/rechimerify milestones list [<player>]` | Level 2 | Prints reached/remaining milestones across Tiers 1–3 and catalog completion ratios (defaults to self). |
| `/rechimerify milestones stats [<player>]` | Level 2 | Prints final aggregated values of all registered `ProgressionStat` entries (defaults to self). |
| `/rechimerify debug digest finish [<targets>]` | Level 2 | Completes all queued stomach samples immediately for targeted players (defaults to self). |
| `/rechimerify debug digest advance <seconds> [<targets>]` | Level 2 | Advances digestion by `1–45` seconds of base time for targeted players (defaults to self). |
| `/rechimerify debug traits [<target>]` | Level 2 | Prints resolved complexity, organ load, compatibility multiplier, load zone, upkeep, attributes, behaviors, and weaknesses for a living target (defaults to self). |
| `/rechimerify debug anatomy reset [<targets>]` | Level 2 | Resets live grafted anatomy back to the entity's native body (`AssemblyState.EMPTY`), switches any active morph preset back to `BASE_SLOT`, stops active held skills, and breaks any active `BiteLatch`, while **preserving** origin race, DNA, skills, mastery, saved presets, base quick-slot bindings, metabolism, and milestones (defaults to self; available strictly under `debug anatomy` with no short `debug reset` alias). |
| `/rechimerify debug [anatomy] inspect <target>` | Level 2 | Lists root body, native/empty sockets, and installed grafts on a living entity. |
| `/rechimerify debug [anatomy] install\|replace <target> <parent> <socket> <donor> <variant> <part> <plug> <fitting>` | Level 2 | Directly grafts or replaces an organ on a living entity (`body` for root). |
| `/rechimerify debug [anatomy] remove\|restore <target> <parent> <socket>` | Level 2 | Detaches a graft or restores a native part on a living entity. |
| `/rechimerify debug [anatomy] fit <target> <parent> <socket> <fitting>` | Level 2 | Changes the connector fitting orientation of an installed graft. |

### Reload Sync & Catalog Diagnostics

- **Datapack verification:** Run `/datapack list enabled` to confirm loaded packs and `/reload` to apply edits. On `/reload`, `rechimerify_traits` skips individual malformed files while keeping valid entries (unless table publish fails), whereas `rechimerify_adaptations` and `rechimerify_milestones` reload atomically and retain the previous table if any file is invalid.
- **Non-blocking `CatalogDigest` check:** On datapack sync (`OnDatapackSyncEvent`), the server sends a deterministic SHA-256 `sync_catalog_digest` (`CatalogDigest`) covering registered races, anatomy profiles/geometry, and skills per mod namespace. If a client's catalog differs, it logs the changed/missing/extra namespaces and prints a one-time non-blocking chat warning without disconnecting the player.

### GameRules

| GameRule | Default | Behavior |
|---|---|---|
| `rechimerifyAutoDefaultRace` | `false` | When `true`, players joining or respawning without a race are automatically assigned `race.defaultFallbackRace` without opening the selection screen or firing `RaceSelectPromptEvent`. |
| `rechimerifyAutoHumanRace` | `false` | Backwards-compatible alias with identical behavior; enabling either rule activates auto-assignment. |
| `rechimerifyGriefing` | `true` | Controls whether abilities from ReChimerify and its add-ons are allowed to break or modify blocks and the world environment (exposed to add-ons via `ChimeraApi.isAbilityGriefingEnabled(Level)` and `SkillContext.canGrief()`). |

### Per-World Server Config (`<world>/serverconfig/rechimerify-server.toml`)

```toml
[race]
# Allow non-operator players to re-open the Race Selection screen via /rechimerify race select.
allowRaceReselectCommand = false

# Fallback playable race ID used by DefaultRacePolicy when auto-assigning or closing race selection.
# Must be a valid ResourceLocation string; falls back to "rechimerify:human" or the first selectable PlayableRace.
defaultFallbackRace = "rechimerify:human"
```

### Client Config (`config/rechimerify-client.toml`)

```toml
# Show translucent ReChimerify keybind hints to the right of the crosshair.
showHudHints = true

# First-person and third-person camera adjustments for chimera anatomy.
[camera]
# Automatically pull back the third-person camera based on chimera hitbox size.
adaptiveThirdPersonCamera = true
# Multiplier for extra third-person camera distance (1.0 = default curve, 0.5 = closer, 2.0 = farther).
# Range: 0.5 ~ 2.0
thirdPersonCameraScale = 1.0
# Move the first-person camera and crosshair raycast to the chimera's primary head 3D position.
firstPersonHeadCamera = true
# Fraction of horizontal X/Z head offset applied in first person (1.0 = full head position, 0.0 = vertical Y only).
# Range: 0.0 ~ 1.0
firstPersonHeadOffsetScale = 1.0
# Smoothly fly the first-person camera along with the head biomass during morph animations.
morphCameraTransition = true

# Show learned skills of each rarity in the Skills menu.
[skillFilters]
common = true
rare = true
epic = true
legendary = true
mythic = true
```
