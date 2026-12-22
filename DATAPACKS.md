# ReChimerify Datapacks & Server Administration (0.6.5)

ReChimerify **0.6.5** provides three reloadable datapack registries synchronized automatically to clients on join and `/reload` via zlib-compressed chunked packets (up to `16 MiB` uncompressed / `64 × 256 KiB` compressed chunks per table), plus operator commands, GameRules, per-world server config, and client config.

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

Parsed by `TraitReloadService` over registered `BaseRace.defaultTraits()` and `RegisterOrganTraitsEvent`. Up to `4096` species entries and up to `32` patch layers per species are supported (`16 MiB` uncompressed chunked sync budget). Individual malformed trait files log an error and are skipped; table-level publish failures keep the previous table.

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

**Resolution priority:** For each part, ReChimerify layers `all` → `roles[part.role]` → `parts[part.id]`, followed by any `"mode": "patch"` files sorted by resource key. Attributes accumulate, abilities union without duplicates, and the last specified `load` or `root_scale` wins.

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
<summary>Built-in <code>rechimerify:organ_ability</code> IDs (41 total, <code>AbilityIds</code>)</summary>

- **Flight (3):** `rechimerify:wing_flap`, `rechimerify:wing_flight`, `rechimerify:creative_flight`
- **Movement & terrain (6):** `rechimerify:wall_climb`, `rechimerify:web_immunity`, `rechimerify:glide`, `rechimerify:lava_walk`, `rechimerify:powder_snow_walk`, `rechimerify:berry_bush_immunity`
- **Thermal, breathing & immunities (8):** `rechimerify:fire_immunity`, `rechimerify:freeze_immunity`, `rechimerify:no_fall_damage`, `rechimerify:aquatic_breathing`, `rechimerify:wither_immunity`, `rechimerify:poison_immunity`, `rechimerify:effect_immunity`, `rechimerify:rotten_immunity`
- **Combat defense (6):** `rechimerify:magic_resistance`, `rechimerify:shell_back_resist`, `rechimerify:crouch_shell`, `rechimerify:projectile_deflect`, `rechimerify:shell_projectile_block`, `rechimerify:wither_shield`
- **Combat offense & retaliation (8):** `rechimerify:poison_strike`, `rechimerify:fire_strike`, `rechimerify:golem_knockup`, `rechimerify:wither_strike`, `rechimerify:hunger_strike`, `rechimerify:frost_strike`, `rechimerify:thorns`, `rechimerify:poison_thorns`
- **Senses & regeneration (3):** `rechimerify:night_vision`, `rechimerify:vibration_sense`, `rechimerify:natural_regen`
- **AI presence (4):** `rechimerify:feline_presence`, `rechimerify:canine_presence`, `rechimerify:arachnid_repel`, `rechimerify:ender_stare_immunity`
- **Weaknesses (3):** `rechimerify:weak_sunlight`, `rechimerify:weak_water`, `rechimerify:heavy_sinker`

</details>

---

## 2. Adaptation Sources (`data/<ns>/rechimerify_adaptations/*.json`)

Parsed atomically by `AdaptationReloadService` over `DonorRace.adaptationGrants()` and `RegisterAdaptationSourcesEvent`. Entity-type tags expand into concrete species when NeoForge fires `TagsUpdatedEvent` (`SERVER_DATA_LOAD`). Table limits: up to `1024` adaptations, `256` normalized entries per rule, and `4096` distinct source species per rule (`16 MiB` uncompressed chunked sync budget). If any file is invalid or references an unknown adaptation or entity type, the entire reload safely keeps the previous table.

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

Parsed atomically by `MilestoneReloadService` over the `rechimerify:library_milestone` registry (`21` built-in milestones across 3 tiers) and `RegisterLibraryMilestonesEvent`. Up to `2048` milestones total, `32` modifiers per milestone, and composite condition nesting depth up to `8` (`16 MiB` uncompressed chunked sync budget).

### Top-Level Fields

| Field | Required | Description |
|---|---|---|
| `id` | No | Target milestone ID. Defaults to the file's resource ID (`<ns>:<path>`). |
| `mode` | No | `"patch"` (default: create new or append modifiers / update fields on existing), `"replace"` (define/overwrite completely; requires `condition`), or `"remove"` (delete milestone `id`). |
| `replace_all` | No | Boolean (default `false`; only valid with `mode: "replace"`). Clears all prior milestones before adding this entry. |
| `sort_order` | No | Integer display/evaluation order (defaults to existing order on `patch`, or `1000` for new/replaced entries). |
| `condition` | Conditional | Required for `replace` and new `patch` milestones; optional when patching an existing milestone. |
| `modifiers` | No | Array of `ProgressionModifier` objects (0–32). |

### Supported `condition` Types (`LibraryCondition`)

| `type` | Tier | Fields |
|---|---|---|
| `points_at_least` | 1 | `points` (integer `>= 0`) |
| `species_study` | 2 | `species` (entity ID), `tier` (`"basic"`, `"advanced"`, or `"full"`, default `"full"`; `"none"` rejected) |
| `species_tag_completed` | 2 | `tag` (`RaceTags` ID; requires every catalog donor carrying that tag to reach `100%` mastery; `false` if empty; built-in category tags: `rechimerify:aquatic`, `rechimerify:nether`, `rechimerify:end`, `rechimerify:passive`, `rechimerify:hostile`, `rechimerify:boss`) |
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
- `rechimerify:active_skill_slots` (`Integer`, base `1`, clamp `>= 0`; built-in milestones reach `3`; engine quick-key cap `3` for `Z / X / C`)
- `rechimerify:morph_cooldown_ticks` (`Integer`, base `50`, clamp `>= 0`)
- `rechimerify:upkeep_discount_percent` (`Double`, base `0.0`, clamp `0.0–90.0`)
- `rechimerify:scale_limits` (`ScaleBounds`, default `[0.10, 2.00]`; *Elastic Frame* expands to `[0.05, 2.50]`; any expansion beyond default also unlocks torso scaling)
- `rechimerify:extra_back_sockets` (`Integer`, base `0`, clamp `>= 0`)
- `rechimerify:universal_connectors` (`Boolean`, default `false`)
- `rechimerify:hand_digestion` (`Boolean`, default `false`)

Global DNA Library storage holds up to `4096` mastered/archived variants (`GenomeProgression.MASTERY_LIMIT`).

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

| Command | Permission | Effect |
|---|---|---|
| `/rechimerify race get [<target>]` | Level 2 | Displays the living target's origin race name and registry ID (defaults to self). |
| `/rechimerify race set <target> <race_id>` | Level 2 | Assigns a compatible race to a living entity (`PlayableRace` for players, non-playable/non-null for mobs). |
| `/rechimerify race reset [<player>]` | Level 2 | Clears origin race (keeping DNA and presets) and re-runs the selection prompt (defaults to self). |
| `/rechimerify race select` | Level 2, or all players if `allowRaceReselectCommand = true` | Reopens race selection if unassigned, or anytime (clearing current race once sent) when reselect is enabled in config. |
| `/rechimerify grant <player> all` | Level 2 | Grants 100% DNA across catalog variants (up to the `4096`-variant storage limit) and refills biomass. |
| `/rechimerify grant <player> stage1` | Level 2 | Grants 4 samples for every species tagged `rechimerify:stage_1_kit` (`15` built-in starter species). |
| `/rechimerify grant <player> <entity> [<samples>]` | Level 2 | Grants `1–64` samples (default `2`) for the species' representative variant. |
| `/rechimerify reset <player> [all]` | Level 2 | Resets DNA, digestion, mastery, cooldowns, active statuses, presets, and bindings, returning to native body with `100` biomass (keeps origin race). |
| `/rechimerify reset <player> <entity>` | Level 2 | Forgets all variants, mastery, cooldowns, and skills of one donor species and deletes presets that depend on it or become invalid. |
| `/rechimerify milestones list [<player>]` | Level 2 | Prints reached/remaining milestones across Tiers 1–3 and catalog completion ratios (defaults to self). |
| `/rechimerify milestones stats [<player>]` | Level 2 | Prints final aggregated values of all registered `ProgressionStat` entries (defaults to self). |
| `/rechimerify debug digest finish [<player>]` | Level 2 | Completes all queued stomach samples immediately (defaults to self). |
| `/rechimerify debug digest advance <seconds> [<player>]` | Level 2 | Advances digestion by `1–45` seconds of base time (defaults to self). |
| `/rechimerify debug traits [<target>]` | Level 2 | Prints resolved complexity, organ load, compatibility multiplier, load zone, upkeep, attributes, behaviors, and weaknesses for a living target (defaults to self). |
| `/rechimerify debug [anatomy] inspect <target>` | Level 2 | Lists root body, native/empty sockets, and installed grafts on a living entity. |
| `/rechimerify debug [anatomy] install\|replace <target> <parent> <socket> <donor> <variant> <part> <plug> <fitting>` | Level 2 | Directly grafts or replaces an organ on a living entity (`body` for root). |
| `/rechimerify debug [anatomy] remove\|restore <target> <parent> <socket>` | Level 2 | Detaches a graft or restores a native part on a living entity. |
| `/rechimerify debug [anatomy] fit <target> <parent> <socket> <fitting>` | Level 2 | Changes the connector fitting orientation of an installed graft. |

### GameRules (`ReChimerifyGameRules`)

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
