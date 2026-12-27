# ReChimerify Add-on Developer Guide (API v8)

ReChimerify **0.6.8** exposes a compile-time isolated public API (`ChimeraApi.API_VERSION = 8`) for Minecraft **1.21.1** / NeoForge **21.1.x** (`[21.1.197,21.2)`) / Java **21**. Built-in mod content compiles against the exact same public common API, giving external add-ons first-class access to races, dedicated race signature skills, organs, skills (including holdable active skills), statuses, progression, and custom client models. API v8 is strictly backward-compatible with API v7, and the on-disk save schema (`SCHEMA_VERSION = 6`) is unchanged.

See also: [README.md](README.md) · [DATAPACKS.md](DATAPACKS.md) · [LICENSE](LICENSE)

---

## 1. Gradle Setup & Isolation

Add the public ReChimerify API Maven repository to your add-on's `build.gradle`:

```groovy
repositories {
    maven { url = 'https://vokaptv.github.io/ReChimerify-API/maven' }
    maven { url = 'https://cursemaven.com' } // or https://api.modrinth.com/maven
    mavenCentral()
}

dependencies {
    compileOnly "net.gamev.rechimerify:rechimerify-api:0.6.8"
    // Runtime mod JAR for dev testing (replace <fileId> with the CurseForge file ID for ReChimerify 0.6.8):
    // localRuntime "curse.maven:rechimerify-1839266:<fileId>"
    // Or via Modrinth Maven (when published there):
    // localRuntime "maven.modrinth:rechimerify:<version>"
}
```

IntelliJ IDEA automatically downloads `rechimerify-api-0.6.8-sources.jar` alongside `rechimerify-api`, giving you full public API source navigation and Javadoc in the IDE.

> **Local / internal development:** When developing alongside the core repository locally, run `.\gradlew.bat publishToMavenLocal --no-daemon` in `ReChimerify` and consume `mavenLocal()` with `compileOnly "net.gamev.rechimerify:rechimerify:0.6.8:api"` (or `net.gamev.rechimerify:rechimerify-api:0.6.8`) and `localRuntime "net.gamev.rechimerify:rechimerify:0.6.8"`.

Declare the dependency in your add-on's `META-INF/neoforge.mods.toml`:

```toml
[[dependencies.exampleaddon]]
modId = "rechimerify"
type = "required"
versionRange = "[0.6.8,0.7)"
ordering = "AFTER"
side = "BOTH"
```

**Isolation rules:**
- Import **only** types under `net.gamev.rechimerify.api.*` (verified by compile-time API isolation checks on `rechimerify-api-0.6.8.jar` / `rechimerify-0.6.8-api.jar`).
- Never reference `net.gamev.rechimerify.api.client.*` (or Minecraft/NeoForge client classes) from common or dedicated-server code; register client visuals and model sources strictly on `Dist.CLIENT` (recommended: enforce via a `jdeps` client-side isolation gate in your add-on build).
- `net.gamev.rechimerify.api.client.*` contains **zero** GeckoLib imports: model resolution helpers such as `DonorVisuals.resolveModel(...)` and `DonorVisuals.resolveFallbackModel(...)` are completely engine-agnostic. If your add-on interacts directly with GeckoLib, LLibrary, Origins, or another third-party mod's classes, isolate those references inside dedicated `compat` packages behind a `ModList.get().isLoaded(...)` guard.

---

## 2. Registries (`ChimeraRegistries`) & `ChimeraModule` SPI

ReChimerify creates **8 synchronized NeoForge registries** (`sync(true)`). All keys live in `net.gamev.rechimerify.api.ChimeraRegistries` and use `DeferredRegister.create(key, modId)` on your mod event bus. There is no lazy runtime registration—declare all entries during mod startup.

| Registry Key Constant | Registry ID | Entry Type | Facade / Notes |
|---|---|---|---|
| `ChimeraRegistries.RACES` | `rechimerify:race` | `BaseRace` | `ChimeraRaces.KEY` (`PlayableRace`, `DonorRace`, `SpecialRace`) |
| `ChimeraRegistries.ORGAN_ABILITIES` | `rechimerify:organ_ability` | `OrganAbility` | `ChimeraBehaviors.KEY` (indexed by `HookSet` for O(1) dispatch) |
| `ChimeraRegistries.SKILLS` | `rechimerify:skill` | `Skill` | `ChimeraSkills.KEY` (`ACTIVE` — one-shot or holdable — and `PASSIVE`; max `2048`) |
| `ChimeraRegistries.ADAPTATIONS` | `rechimerify:adaptation` | `Adaptation` | `ChimeraAdaptations.KEY` (max `1024`) |
| `ChimeraRegistries.PROGRESSION_STATS` | `rechimerify:progression_stat` | `ProgressionStat<?>` | `ProgressionStat.REGISTRY_KEY` (typed progression stat keys) |
| `ChimeraRegistries.LIBRARY_MILESTONES` | `rechimerify:library_milestone` | `LibraryMilestone` | `ChimeraMilestones.KEY` (3-tier DNA Library milestones; max `2048`) |
| `ChimeraRegistries.STATUS_TYPES` | `rechimerify:status_type` | `StatusType<?>` | `StatusType.REGISTRY_KEY` (declarative active statuses; max `StatusType.MAX_PERSISTED_STATUSES = 128` persisted per entity) |
| `ChimeraRegistries.STATUS_SYNC_KEYS` | `rechimerify:status_sync_key` | `StatusSyncKey<?>` | `StatusSyncKey.REGISTRY_KEY` (extensible `TRACKING` / `OWNER` synced status values; max `256` entries per snapshot) |

Add-ons may also register declaratively through the `ServiceLoader` SPI `net.gamev.rechimerify.api.spi.ChimeraModule` (`id()`, `register(IEventBus)`, plus optional headless-test catalog accessors) declared in `META-INF/services/net.gamev.rechimerify.api.spi.ChimeraModule`.

---

## 3. Reading & Controlling State

All snapshots are immutable and safe to read on the current logical game thread. Server mutations execute transactionally and sync automatically.

- **`ChimeraApi`** — primary entry point:
  - `ChimeraApi.subject(LivingEntity)` → **`ChimeraSubject`** exposing `entity()`, `race()`, `canAct()`, `eyePosition()` *(added in `0.6.2`)*, `capability(Class)`, `hasCapability(Class)`, and six views: `anatomy()` (including `AnatomyView.syncHeadCamera(float bodyYaw, float horizontalScale)` *(since `0.6.2`)*), `progression()`, `forms()`, `skills()` (`SkillsView.isUnlocked(skillId)` and `unlockedSkills()` always include the entity's registered `BaseRace.signatureSkillId()` even without `SkillSlotsCapability`; `SkillsView.revoke(skillId, source)` performs unified cleanup on `ServerPlayer` — stopping active holds, clearing skill-bound statuses, and pruning quick-slot bindings across base and all saved presets if no other unlock source or `signatureSkillId()` remains — and clears skill statuses on non-player living entities), `statuses()`, `diet()` (including `DietView.biomassDrainPerSecond()` for the unified continuous biomass drain rate in biomass/second, and 5 `default` devour-latch facade methods added in **API v8**: `startDevourLatch()`, `tickDevourLatch()`, `releaseDevourLatch()`, `abortDevourLatch()`, `consumeDevourLatchCooldown()`).
  - `ChimeraApi.toolkit()` → **`SkillToolkit`** composable movement, targeting, combat, overlay, projectile, cloud, attribute, and stance primitives, plus `eyePosition(LivingEntity)` *(since `0.6.2`)*.
  - Shortcuts: `races(Level)`, `race(LivingEntity)`, `anatomy(LivingEntity)`, `identity(LivingEntity)`, `resolve(LivingEntity)`, `profileLookup()`, `profile(...)`, `geometry(...)`, `geometryFor(AnatomyProfile)`, `eyePosition(LivingEntity)` *(since `0.6.2`)*, `isAbilityGriefingEnabled(Level)` *(checks the `rechimerifyGriefing` game rule, defaulting to `true`)*, `progression(Player)`, `snapshot(Player)`, `stat(Player, ProgressionStat<T>)`, `hasAdaptation(Player, ResourceLocation)`, `adaptations(Player)`, `biomass(Player)`, `trySpendBiomass(ServerPlayer, float)`, `addBiomass(ServerPlayer, float)`, `savedFormSlots(Player)`, `activeFormSlot(Player)`, `switchForm(ServerPlayer, int)`, `organTraits(Level)`.
- **`ChimeraRaces`** — `none()`, `of(Entity|LivingEntity)`, `ofEntityType(EntityType<?>)`, `donorRace(ResourceLocation)`, `find(ResourceLocation)`, `all()`, `selectable()`, `donors()`, `setPlayerRace(ServerPlayer, BaseRace)` *(preserves/freezes stored progression across race switches)*, `resetPlayerRace(ServerPlayer)` *(resets back to `NullRace` while preserving stored progression — equivalent to `resetPlayerRace(player, false)`)*, and **`resetPlayerRace(ServerPlayer, boolean resetProgression)`** *(backward-compatible overload returning `boolean`: when `resetProgression` is `true`, wipes all stored progression — DNA library, adaptations, milestones, biomass, digestion queue, skill mastery, external skill grants, cooldowns, active statuses, metabolism, saved forms, and live anatomy — once the player is confirmed to be in `NullRace`; if a `RaceChangeEvent.Pre` listener cancels the reset or substitutes a non-null race, stored progression is left intact and `false` is returned)*.
- **`ChimeraSkills`** — `all()`, `dnaSkills()`, `find(ResourceLocation)`, `grantedBy(ResourceLocation)`, `isLearned(Player, Skill)`, `isEnabled(Player, Skill)`, `enabledSkills(Player)`, `masteryPoints(Player, Skill)`, `remainingCooldown(Player, Skill)`, `setEnabled(ServerPlayer, Skill, boolean)`, `activate(ServerPlayer, Skill)`, `addMasteryPoints(ServerPlayer, Skill, int)`.
- **`ChimeraForms`** — `assemblyCodec()`, `preview(LivingEntity, AssemblyState)`, `preset(Player, int)`, `quickSlots(Player)`, `switchForm(ServerPlayer, int)`, `save(...)`, `delete(...)`, `bind(...)`, `apply(LivingEntity, AssemblyState, AssemblyState)`.
- **`ChimeraDiet`** — `bite(ServerPlayer)`, `createFlesh(FleshKey)`, `origin(ItemStack)`, `fleshKey(LivingEntity)`, `rarity(ResourceLocation)`, `catalogSpecies()`, `queueSample(ServerPlayer, FleshKey)`, `grantStudy(ServerPlayer, FleshKey, int)`, `queue(Player)`, `isUsableDonor(FleshKey)`, `advanceDigestion(ServerPlayer, int)`.
- **`ChimeraBehaviors`** — `find(ResourceLocation)`, `allIds()`, `active(LivingEntity)` for organ ability lookup and active-count queries.
- **`ChimeraAdaptations`** — `all()`, `find(ResourceLocation)`, `has(Player, ResourceLocation)`, `active(Player)`, `grant(ServerPlayer, ResourceLocation)`, `revoke(ServerPlayer, ResourceLocation)`.
- **`ChimeraMilestones`** — `all()`, `all(boolean clientSide)`, `find(ResourceLocation)`, `find(ResourceLocation, boolean clientSide)`, `isReached(Player, ResourceLocation)`, `reached(Player)`.
- **`ReChimerifyServices`** — low-level SPI backing the facades (`races()`, `anatomy()`, `behaviors()`, `adaptations()`, `milestones()`, `skills()`, `forms()`, `diet()`), plus `ReChimerifyServices.find()` (optional lookup without throwing when unbound), `RaceService.resetPlayerRace(ServerPlayer, boolean)` *(binary-compatible `default` method)*, `AnatomyService.eyePosition(LivingEntity)` *(since `0.6.2`)*, and `isAbilityGriefingEnabled(Level)` / `Provider.isAbilityGriefingEnabled(Level)`.

---

## 4. Events (`net.gamev.rechimerify.api.event`)

All 11 events fire on `NeoForge.EVENT_BUS` on the server side. Transactional `Post` events run inside an isolated notification barrier, so listener exceptions never roll back committed state.

| Event | Subtypes / Cancellable | When Fired & Key Controls |
|---|---|---|
| `RaceSelectPromptEvent` | Cancellable | Before sending the built-in race selection screen (`Reason`: `LOGIN_OR_RESPAWN`, `COMMAND_RESET`, `COMMAND_SELECT`). Cancel to suppress, edit `setOfferedRaces` / `setMandatory` / `setFallbackRaceId`, or call `assignRace(PlayableRace)`. |
| `RaceChangeEvent` | `.Pre` (cancellable), `.Post` | Around origin race assignment/reset. `.Pre` can cancel or call `setTarget(BaseRace)`. |
| `MorphEvent` | `.Pre` (cancellable), `.Post` | Around body morphs, preset switches, and collapse reverts. `.Pre` exposes `FormStats`, `loadZone()`, `slot()`, `isCollapseRevert()`, and `setBiomassCost(int)`. |
| `SkillActivateEvent` | `.Pre` (cancellable), `.Post` | Around `SkillKind.ACTIVE` execution (both one-shot and holdable starts, including race signature skills). `.Pre` can cancel or adjust `setBiomassCost(double)` / `setCooldownTicks(int)` (cooldown overrides are preserved across holdable sessions and applied when the hold stops). `.Post` reports `SkillResult` (for holdable skills that continue holding, cooldown starts on hold stop rather than start). |
| `DevourBiteEvent` | `.Pre` (cancellable), `.Post` | Around Devour Bite. `.Pre` can cancel or call `setDamage(float)`. `.Post` reports `damageDealt()`, `killed()`, `absorbed()`. |
| `FoodEffectEvent` | Cancellable | Before applying a rolled `MobEffectInstance` from eaten or Devour-absorbed food (validates non-null `player`, `food`, `effect`). |
| `AnatomyChangedEvent` | Non-cancellable | After a different `AssemblyState` commits on a `LivingEntity` (`previous()`, `current()`; validates non-null `entity`, `previous`, `current`). |
| `ProgressEvent` | 6 non-cancellable subtypes | `.Digested`, `.DnaChanged`, `.AdaptationUnlocked`, `.MilestoneReached`, `.SkillUnlocked` *(fired only on genuine unlock transitions; not duplicated when an external grant is added to a skill already unlocked via DNA, race `signatureSkillId()`, or another source)*, `.StatsRecomputed`. |
| `RegisterOrganTraitsEvent` | Non-cancellable (reload) | During server data reload after `BaseRace.defaultTraits()`, before datapacks (`register` rejects `null` or duplicate `entityType()`; `patch` validates `patchId` via `ResourceIdCodecs.requireValid` and rejects `null` or duplicate `patchId`). |
| `RegisterAdaptationSourcesEvent` | Non-cancellable (reload) | During server data reload before datapacks (`grant`, `grantTag`, `replace`). |
| `RegisterLibraryMilestonesEvent` | Non-cancellable (reload) | During server data reload before datapacks (`register`, `replace`, `remove`). |

> **Race & progression reset policy:**
> - Programmatic `ChimeraRaces.setPlayerRace(player, race)` and `/rechimerify race set` **preserve/freeze** stored DNA, skills, and saved forms across race switches (reverting live morphs when the target race lacks `AnatomyCapability`/`MorphFormsCapability`).
> - `ChimeraRaces.resetPlayerRace(player)` (and `resetPlayerRace(player, false)`) resets the player to `NullRace` while preserving stored progression; `ChimeraRaces.resetPlayerRace(player, true)`, `/rechimerify reset`, and `/rechimerify race reset` wipe both origin race and all stored progression (guarded by `RaceChangeEvent.Pre`).
> - `/rechimerify race select` uses deferred progression reset backed by a persisted `pendingReselectOrigin` (stored under `SCHEMA_VERSION = 6`, surviving relog, server restart, and death, and also honored by `rechimerifyAutoDefaultRace` / `rechimerifyAutoHumanRace` on login/respawn): stored memory stays intact while the selection screen is open and is preserved if the player picks the **same** origin race again. If the player confirms a **different** race, previous progression is cleared transactionally *after* `RaceChangeEvent.Pre` approval and target validation, but strictly *before* the new race's `BaseRace.onAssigned(RaceAssignmentContext)` hook and `RaceChangeEvent.Post` run — guaranteeing that starter `EXTERNAL` skills, `ActiveStatus` instances (including `StatusClearReason.RACE_CHANGE`), or starter DNA granted in `onAssigned` are preserved, while a cancelled `RaceChangeEvent.Pre` or an exception thrown by `onAssigned` rolls back atomically and leaves old progression and `pendingReselectOrigin` untouched.

### Example: Intercepting Race Selection (Origins / Quest Integration)

```java
NeoForge.EVENT_BUS.addListener((RaceSelectPromptEvent event) -> {
    if (event.reason() == RaceSelectPromptEvent.Reason.LOGIN_OR_RESPAWN) {
        // Option A: suppress built-in UI so Origins or a quest assigns the race later
        // event.setCanceled(true);

        // Option B: immediately resolve transactionally with Chimera Hunter
        ChimeraRaces.find(ChimeraRaces.HUNTER_ID)
                .filter(PlayableRace.class::isInstance)
                .map(PlayableRace.class::cast)
                .ifPresent(event::assignRace);
    }
});
```

---

## 5. Custom Content Examples

### 5.1 `PlayableRace`, `SignatureSkillCapability` & `DonorRace`

Races compose **7 `RaceCapability` modules**: `AnatomyCapability`, `DnaLibraryCapability`, `DevourCapability`, `SignatureSkillCapability` *(API v8)*, `MorphFormsCapability` (`FullMorphPolicy.SUPPRESS_ALL` or `FullMorphPolicy.KEEP_ARMOR`), `MetabolismCapability`, and `SkillSlotsCapability`. Register via `DeferredRegister.create(ChimeraRegistries.RACES, modId)`.

- **`SignatureSkillCapability(ResourceLocation skillId)` & `BaseRace.signatureSkillId()` (API v8):** Declares the primary active `Skill` bound to the race's dedicated **`R`** key without requiring `DevourCapability`, `SkillSlotsCapability`, or DNA learning (works for both one-shot and holdable active skills, costs `0` biomass when `MetabolismCapability` is omitted, and appears in the HUD and Skills menu automatically). A race's signature skill is reported as unlocked by `ChimeraSubject.skills().isUnlocked` / `unlockedSkills()` and as enabled by `ChimeraSkills.isEnabled` / `ChimeraSkills.enabledSkills`, receives periodic `Skill.tick(SkillTickContext)` ticks even without `SkillSlotsCapability`, tracks mastery in unified `SkillMastery` (with seamless legacy migration from `bite_mastery_points` under `SCHEMA_VERSION = 6`), can be triggered via `R` or `ChimeraSkills.activate(player, skill)`, and cannot be bound to quick slots `Z/X/C` (`ChimeraSkills.setEnabled(player, skill, true)` returns `SkillActionResult.UNAVAILABLE`, and stale quick-slot bindings matching `signatureSkillId()` are stripped automatically). Resolution order in `BaseRace.signatureSkillId()` / `SignatureSkillCapability.resolveSkillId(race)`:
  1. `SignatureSkillCapability#skillId()` when present;
  2. Backward-compatible fallback to `DevourCapability#innateBiteSkillId()` (or `SignatureSkillCapability.DEFAULT_DEVOUR_BITE_ID` = `rechimerify:devour_bite`) when only `DevourCapability` is declared;
  3. `Optional.empty()` otherwise.
- **`DevourCapability.rangeBonus()` & `DevourCapability.baseJawDamage()` (API v8):** `new DevourCapability(Optional.of(biteSkillId), rangeBonus, baseJawDamage)` adds `rangeBonus` directly into Devour Bite targeting reach and `baseJawDamage` into Devour Bite damage calculation (while `DevourCapability.withSkill(id)` keeps the default `0.0` / `0.0f` values).

```java
// Custom PlayableRace that keeps worn armor active during full morphs and tunes devour reach/jaw damage
public final class ArmoredChimeraRace extends PlayableRace {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("exampleaddon", "armored_chimera");
    private static final ResourceLocation BITE_ID = ResourceLocation.fromNamespaceAndPath("rechimerify", "devour_bite");

    public ArmoredChimeraRace(Map<ResourceLocation, RaceForm> playerForms) {
        super(ID, Set.of(RaceTags.PLAYER, RaceTags.HUMANOID, RaceTags.CHIMERA_HOST), playerForms,
                AnatomyCapability.FULL,
                DnaLibraryCapability.STANDARD,
                new DevourCapability(Optional.of(BITE_ID), 0.75, 2.0f), // +0.75 block reach, +2.0 jaw damage
                new MorphFormsCapability(MorphFormsCapability.DEFAULT_BASE_SLOT, FullMorphPolicy.KEEP_ARMOR),
                SkillSlotsCapability.STANDARD,
                MetabolismCapability.STANDARD);
    }
}

// Standalone PlayableRace binding a custom Skill to 'R' with NO DevourCapability and NO SkillSlotsCapability
public final class SirenRace extends PlayableRace {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("exampleaddon", "siren");
    public static final ResourceLocation SIREN_CALL = ResourceLocation.fromNamespaceAndPath("exampleaddon", "siren_call");

    public SirenRace(Map<ResourceLocation, RaceForm> playerForms) {
        super(ID, Set.of(RaceTags.PLAYER, RaceTags.HUMANOID), playerForms,
                SignatureSkillCapability.of(SIREN_CALL));
    }
}

// Custom DonorRace with pre-baked geometry JSON and linked DNA skill
public final class ReefFishRace extends DonorRace {
    public static final ResourceLocation SPECIES = ResourceLocation.fromNamespaceAndPath("exampleaddon", "reef_fish");
    public static final ResourceLocation PULSE_SKILL = ResourceLocation.fromNamespaceAndPath("exampleaddon", "reef_pulse");

    public ReefFishRace() {
        super(SPECIES, SPECIES, SpeciesClass.MYTHIC,
                Set.of(RaceTags.AQUATIC, RaceTags.FISH, RaceTags.PASSIVE),
                VariantIds.STANDARD,
                formsOf(RaceForm.fromResource(
                        VariantIds.STANDARD, buildProfile(), ReefFishRace.class, "/exampleaddon/reef_fish.json")),
                SpeciesTraits.builder(SPECIES).all(PartTrait.EMPTY).build());
    }

    private static AnatomyProfile buildProfile() {
        return new AnatomyLayout()
                .head("head").body("body")
                .parts(PartRole.FIN, "left_fin", "right_fin", "tail_fin")
                .build(SPECIES);
    }

    @Override public Optional<ResourceLocation> dnaSkillId() { return Optional.of(PULSE_SKILL); }
}
```

> **Devour Bite & deferred-drop modded mobs:** `DonorRace#discardOnDevourKill()` defaults to `!tags().contains(RaceTags.BOSS)`—that is, `true` for regular mobs and already `false` for donors tagged with `RaceTags.BOSS` (override to `false` for non-boss mobs with custom death animations that must stay alive during their death sequence, or to `true` if a boss should discard immediately). For modded mobs and bosses that drop loot asynchronously after `die()` (for example in `dropAfterDeathAnim` / `tickDeath`), ReChimerify automatically tracks devoured targets internally so the delayed `LivingDropsEvent` suppresses duplicate DNA ingestion and flesh drops while still absorbing food drops—no extra add-on hooks are needed.

### 5.2 `OrganAbility` + `HookSet`

Declare only the `AbilityHook` flags you implement so the runtime pre-indexes your ability for O(1) dispatch (`DeferredRegister.create(ChimeraRegistries.ORGAN_ABILITIES, modId)`):

```java
public final class AbyssalSightAbility implements OrganAbility {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("exampleaddon", "abyssal_sight");

    @Override public ResourceLocation id() { return ID; }
    @Override public HookSet hooks() { return HookSet.of(AbilityHook.NIGHT_VISION, AbilityHook.ATTRIBUTES); }
    @Override public float nightVisionStrength(LivingEntity viewer) { return viewer.isUnderWater() ? 1.0f : 0.35f; }

    @Override
    public void collectAttributes(AttributeCollector out, int copies, OrganContext context) {
        out.accept(AttributeBonus.add(Attributes.OXYGEN_BONUS, 2.0 * copies));
    }
}
```

### 5.3 `Skill`, `SkillToolkit`, `StatusType` & `StatusSyncKey`

```java
var syncKeys = DeferredRegister.create(ChimeraRegistries.STATUS_SYNC_KEYS, "exampleaddon");
var statuses = DeferredRegister.create(ChimeraRegistries.STATUS_TYPES, "exampleaddon");
var skills   = DeferredRegister.create(ChimeraRegistries.SKILLS, "exampleaddon");

StatusSyncKey<Boolean> surgeGlowKey = StatusSyncKey.trackingBoolean(false);
var surgeGlow = syncKeys.register("surge_glow", () -> surgeGlowKey);

var reefSurge = statuses.register("reef_surge", () -> TimedBuffStatus.typeBuilder()
        .clock(StatusClock.WORLD_TIME)
        .mergePolicy(StatusMergePolicy.REPLACE)
        .clearOnAllTransient()
        .clearOn(StatusClearReason.SKILL_DISABLED)
        .boundSkill(ReefFishRace.PULSE_SKILL)
        .syncFlag(surgeGlowKey, true)
        .build());

var reefPulse = skills.register("reef_pulse", id -> Skill.activeBuilder(id)
        .rarity(SpeciesClass.MYTHIC)
        .dna(ReefFishRace.SPECIES, DnaUnderstanding.BASIC)
        .useCost(10f)
        .cooldown(60)
        .onExecute(ctx -> {
            ctx.subject().statuses().apply(reefSurge.get(), 40);
            return ctx.toolkit().dash(DashSpec.forward(0.6, 0.08)).execute(ctx.subject());
        })
        .build());

var tideHeart = skills.register("tide_heart", id -> Skill.passiveBuilder(id)
        .rarity(SpeciesClass.RARE)
        .dna(ReefFishRace.SPECIES, DnaUnderstanding.FULL)
        .tickInterval(20)
        .onTick(ctx -> { if (ctx.player().isInWater()) ctx.player().heal(0.5f); })
        .build());
```

> **Subclassing `Skill` notes:** Override **`Skill.tick(SkillTickContext)`** for periodic server ticks (`ActiveBuilder.onTick` and `PassiveBuilder.onTick` delegate to `Skill.tick(SkillTickContext)`). On `Skill.Properties`, calling `unlockCondition(condition)` with any non-`UnlockCondition.DnaThreshold` condition clears any previously set `dna(...)` (`dna()` returns `null`, `dnaRequirement()` returns `Optional.empty()`).

#### Holdable Active Skills & Cooldown Controls (API v7 / v8)

`SkillKind` remains strictly `{ ACTIVE, PASSIVE }` (there is no separate `CHANNELED` kind). Any `ACTIVE` skill can opt into hold-to-sustain behavior via `Skill.Properties` / `Skill.ActiveBuilder` or by subclassing `Skill`:

- **Configuration & getters:** `holdable()`, `holdable(boolean)` (`false` also clears `maxHeldTicks`), `maxHeldTicks(int)` (`0` = unlimited duration; any value `> 0` automatically enables `holdable`), and getters `isHoldable()`, `maxHeldTicks()`, `maxHeldTicks(Player)`, and `maxHeldTicks(ServerPlayer)`.
- **Load-zone cooldown scaling (API v8):** `ignoreLoadZoneCooldown()` and `scaleCooldownWithLoadZone(boolean)` on `Skill.Properties` / `Skill.ActiveBuilder` (readable via `Skill.scalesCooldownWithLoadZone()`, default `true`) let a skill keep its base cooldown regardless of `LoadZone` (for example, built-in `rechimerify:devour_bite` opts out via `.ignoreLoadZoneCooldown()`).
- **Functional interfaces & builder hooks:** `Skill.HoldTickHandler` (`onHeld(ctx, heldTicks)`), `Skill.HoldEndHandler` (`onRelease(ctx, heldTicks)` / `onHeldStop(ctx, heldTicks)`), and `Skill.HoldCooldownFunction` (`holdCooldown((ctx, heldTicks) -> ticks)`). Registering `onHeld`, `onRelease`, or `onHeldStop` on `Skill.ActiveBuilder` enables `holdable` automatically.
- **Lifecycle:**
  1. `activate(SkillContext)` runs on press (for `isHoldable()` skills it defaults to `SkillResult.SUCCESS`, so you only need to implement `onHeld` unless you want custom start logic).
  2. Immediately on the start tick, the server invokes `onHeld(ctx, 0)`. While it returns `true`, the server advances `onHeld(ctx, heldTicks)` (`1, 2, ...`) each tick until `onHeld` returns `false`, `maxHeldTicks` is reached, the player releases the key, or an interrupt/cleanup occurs (such as `INTERRUPTED`, death, logout, teleport, dimension/race/form change, slot rebind, `SPECTATOR`, or exhaustion collapse).
  3. `onRelease(ctx, heldTicks)` runs **only** on voluntary key release (before `onHeldStop`).
  4. `onHeldStop(ctx, heldTicks)` is guaranteed to run **exactly once** per successful start, regardless of why the hold ended.
  5. `cooldownTicks(ctx, heldTicks)` is evaluated and started when the hold stops (not on press), preserving any `SkillActivateEvent.Pre` cooldown override and scaling with `LoadZone` (unless `scalesCooldownWithLoadZone()` is `false`) and organ cooldown modifiers. Up to 3 quick-key slots (`Z / X / C`) plus the race's signature slot (`R`) can be held concurrently and independently.
- **Devour-latch facade on `DietView` (API v8):** Built-in `rechimerify:devour_bite` (`DevourBiteSkill`, `MASTERY_TARGET = 10_000`, `.ignoreLoadZoneCooldown()`, with `cooldownTicks(Player)` and `cooldownTicks(SkillContext)` scaling from `60` ticks down to `30` ticks at 100% mastery) runs as a real holdable signature skill backed by 5 `default` methods on `DietView` (`startDevourLatch()`, `tickDevourLatch()`, `releaseDevourLatch()`, `abortDevourLatch()`, and `consumeDevourLatchCooldown()`), allowing add-ons to build custom holdable devour variants cleanly through `ctx.subject().diet()`. Any active devour latch—including programmatic latches started directly via `DietView.startDevourLatch()` outside held skill slots—is automatically aborted on all lifecycle transitions (death, logout, teleport, dimension change, race change, `SPECTATOR`, and exhaustion collapse). The client's world-anchored directional tear-ring overlay (`BiteLatchOverlay`) and 3D biomass jaw animation (`BiteMouthRenderer`) automatically render for any custom holdable devour skill driven through `DietView`.
- **Continuous drain & mastery helpers on `SkillContext`:**
  - `ctx.tryDrainBiomass(double amount)` — honors `player.isCreative()` and `MetabolismCapability`, scales `amount` by `LoadZone` without integer rounding, drains through upkeep, and feeds the unified continuous drain-rate tracker (`DietView.biomassDrainPerSecond()` / `ClientChimeraView.biomassDrainPerSecond()`). Returns `false` if biomass is insufficient.
  - `ctx.awardMastery(int points)` — grants mastery points to the currently executing skill with batched syncing (syncs immediately when the visible mastery `%` changes).

```java
var reefStream = skills.register("reef_stream", id -> Skill.activeBuilder(id)
        .rarity(SpeciesClass.MYTHIC)
        .dna(ReefFishRace.SPECIES, DnaUnderstanding.ADVANCED)
        .maxHeldTicks(100) // > 0 enables holdable automatically (0 = unlimited)
        .onHeld((ctx, heldTicks) -> {
            if (!ctx.tryDrainBiomass(0.25)) return false; // 5 biomass/sec at Steady
            if (heldTicks % 10 == 0) {
                ctx.awardMastery(10);
            }
            return true;
        })
        .onRelease((ctx, heldTicks) -> {
            // Optional burst/finisher on voluntary release only
        })
        .onHeldStop((ctx, heldTicks) -> {
            // Guaranteed cleanup once per successful start (release, empty biomass, interrupt, etc.)
        })
        .holdCooldown((ctx, heldTicks) -> 20 + heldTicks / 2)
        .build());
```

> **Primary-head eye origin in `0.6.2`:** In `0.6.2`, `SkillContext.capture(...)` automatically raycasts from the caster's effective primary-head eye position (`ChimeraApi.eyePosition(player)` / `ctx.eyePosition()` / `ctx.subject().eyePosition()` / `ctx.toolkit().eyePosition(entity)`), accounting for first-person head offsets and wall clipping. Prefer `ctx.eyePosition()` over raw `ctx.player().getEyePosition()` when spawning skill projectiles, rays, or breath particles so they align with the player's primary head.

> **Ability griefing game rule (`rechimerifyGriefing`):** Server administrators can toggle whether abilities from ReChimerify and add-ons may break or modify blocks and the world environment via `/gamerule rechimerifyGriefing <true|false>` (defaults to `true`). Always guard block destruction, terrain deformation, fire placement, or explosive block damage with `ctx.canGrief()` inside `Skill` handlers or `ChimeraApi.isAbilityGriefingEnabled(level)` in `OrganAbility` / projectile / entity code (both return `true` safely when `level` is `null` or in isolated tests).

#### Skill Damage Attribution & Ranged vs. Melee Semantics

When dealing damage from custom `Skill` or `OrganAbility` code, always pay attention to both **player attribution** and **damage-type semantics**:

1. **Always attribute kills and hits to the casting `ServerPlayer` (`source.getEntity() == player`):**
   - Donor flesh (`rechimerify:flesh`) only drops on `LivingDropsEvent` when `event.getSource().getEntity() instanceof ServerPlayer`, and ReChimerify's skill combat pipeline only applies `SKILL_MODIFIER` organ-ability scaling and recursion isolation when the damage source is attributed to the casting player.
   - **Avoid unattributed vanilla `DamageSources` helpers** such as `damageSources().generic()`, `damageSources().freeze()`, `damageSources().onFire()`, or `damageSources().magic()`—they create a `DamageSource` with `getEntity() == null`, which silently prevents `rechimerify:flesh` drops, kill attribution, and `SKILL_MODIFIER` scaling.
   - **Preferred path:** call `ctx.toolkit().dealDamage(ctx.subject(), target, SkillDamage.of(id(), damageType, amount))`. `dealDamage` builds a player-attributed `DamageSource(typeHolder, caster)` for any `ResourceKey<DamageType>` (including `DamageTypes.FREEZE`, `DamageTypes.ON_FIRE`, `DamageTypes.THROWN`, or a custom datapack `DamageType`), enforces target attackability (`ctx.toolkit().targets().isAttackable(...)`), applies `SKILL_MODIFIER` scaling, and isolates recursion inside the skill execution scope (`ctx.toolkit().combat().supplyInSkillScope(...)`).
   - Alternatively, use attributed vanilla `DamageSources` (`thrown(shot, caster)`, `indirectMagic(direct, caster)`, `sonicBoom(caster)`, `playerAttack(caster)` for melee) or `ctx.toolkit().combat().piercingHit(...)`.
2. **Never use melee `playerAttack` on ranged, projectile, beam, or AoE skills:**
   - `ctx.toolkit().combat().isMeleeAttack(source)` returns `true` for `DamageTypeTags.IS_PLAYER_ATTACK` (`playerAttack`), `DamageTypes.MOB_ATTACK`, `DamageTypes.MOB_ATTACK_NO_AGGRO`, and `DamageTypes.STING`.
   - Using `player.damageSources().playerAttack(player)` (or `DamageTypes.PLAYER_ATTACK`) on ranged projectiles, beams, or AoE bursts falsely triggers melee-only `OrganAbility` on-hit procs (such as `poison_strike`, `fire_strike`, `frost_strike`, `golem_knockup`, or add-on melee traits).
   - For ranged and projectile hits, use `caster.damageSources().thrown(shot, caster)` or `SkillDamage.of(id(), DamageTypes.THROWN, amount)` (or `DamageTypes.FREEZE`, `DamageTypes.ON_FIRE`, `indirectMagic`, `sonicBoom`, or a custom non-melee `DamageType`), reserving `playerAttack` strictly for melee strikes.

```java
// Attributed elemental AoE/cone damage (drops rechimerify:flesh, scales with SKILL_MODIFIER, non-melee)
SkillDamage freezeHit = SkillDamage.of(id(), DamageTypes.FREEZE, 10.0f);
for (LivingEntity target : ctx.toolkit().targets().arc(ctx.player(), 12.0, 70.0)) {
    ctx.toolkit().dealDamage(ctx.subject(), target, freezeHit);
}

// Attributed non-melee projectile hit (prevents melee-only OrganAbility procs)
ctx.toolkit().projectiles().throwItem(ctx.player(), id(), visualStack, ctx.player().getLookAngle(),
        1.6f, ctx.mastery(), 18.0, (caster, shot, hit, mastery) -> {
            if (hit instanceof EntityHitResult ehr && ehr.getEntity() instanceof LivingEntity target
                    && ctx.toolkit().targets().isAttackable(caster, target)) {
                target.hurt(caster.damageSources().thrown(shot, caster), (float) (5.0 + 3.0 * mastery));
            }
        });
```

### 5.4 `ProgressionStat`, `Adaptation` & `LibraryMilestone`

```java
ResourceLocation resonanceId = ResourceLocation.fromNamespaceAndPath("exampleaddon", "reef_resonance");
var stats       = DeferredRegister.create(ChimeraRegistries.PROGRESSION_STATS, "exampleaddon");
var adaptations = DeferredRegister.create(ChimeraRegistries.ADAPTATIONS, "exampleaddon");
var milestones  = DeferredRegister.create(ChimeraRegistries.LIBRARY_MILESTONES, "exampleaddon");

var reefResonance = stats.register("reef_resonance", () ->
        ProgressionStat.doubleStat(resonanceId, 1.0, ProgressionAggregator.ADD_DOUBLE));

var reefAffinity = adaptations.register("reef_affinity", id -> Adaptation.builder(id)
        .accentColor(0xFF50D8C6)
        .modifier(ProgressionModifier.add(resonanceId, 0.25))
        .build());

var catalogMaster = milestones.register("catalog_master", id -> LibraryMilestone.builder(id)
        .sortOrder(1000)
        .condition(LibraryCondition.completionRatio(CompletionScope.namespace("exampleaddon"), 1.0))
        .modifier(ProgressionModifier.add(resonanceId, 0.5))
        .build());
```

Read custom stats with `ChimeraApi.stat(player, reefResonance.get())`.

---

## 6. Client Visuals & Custom Model Engines (`api.client`)

Register all client visuals inside `FMLClientSetupEvent#enqueueWork` on `Dist.CLIENT`.

### 6.1 Vanilla-Layer Donor Visuals (`DonorVisuals.register`)

```java
DonorVisuals.register(ReefFishRace.SPECIES, DefaultDonorRenderAdapter.builder(ReefGraftModel::new)
        .texture(variant -> ResourceLocation.fromNamespaceAndPath("exampleaddon", "textures/entity/reef_fish.png"))
        .prepareActor((actor, variant) -> actor.setGlowingTag(variant.equals(DEEP_VARIANT)))
        .build());
```

Implement `DonorRenderAdapter` directly for custom pose sync, procedural segments, or socket kinematics overrides. `DonorRenderAdapter.ProceduralSegments(byPath, extraChildPath)` defensively deep-copies both maps, every segment list, and each `Matrix4f` matrix (rejecting `null` keys, lists, or matrices).

### 6.2 Engine-Agnostic Models (`DonorVisuals.registerModelSource`)

For GeckoLib, Citadel, Blockbench, or procedural bone rigs **without** any `ModelLayerLocation` or `ModelPart`, register a `DonorModelSource`:

```java
DonorVisuals.registerModelSource(CRYSTAL_MODEL_ID, (profile, variant) -> new DonorModelInstance() {
    private final Map<String, DonorBone> bones = Map.of(
            "", new DonorBone("", new Matrix4f(), List.of()),
            "body", new DonorBone("body", new Matrix4f().translation(0f, 0.75f, 0f),
                    List.of(DonorCube.axisAligned(-4f, -4f, -4f, 4f, 4f, 4f))),
            "body/head", new DonorBone("body/head", new Matrix4f().translation(0f, 0.5f, 0f),
                    List.of(DonorCube.transformed(-4f, -4f, -2f, 4f, 0f, 2f,
                            new Matrix4f().rotateY((float) Math.toRadians(45.0)))))
    );
    private final List<DonorRenderLayer> layers = List.of(
            DonorRenderLayer.base(BASE_TEX, RenderType.entityCutoutNoCull(BASE_TEX)),
            DonorRenderLayer.emissive(EYES_TEX) // fullBright = true (LightTexture.FULL_BRIGHT)
    );

    @Override public Map<String, DonorBone> bones() { return bones; }

    @Override
    public DonorPoseSnapshot restPose() {
        var b = DonorPoseSnapshot.builder();
        bones.forEach((path, bone) -> b.frame(path, bone.restFrame()));
        return b.build();
    }

    @Override
    public DonorPoseSnapshot samplePose(DonorPoseRequest req) {
        return DonorPoseSnapshot.builder()
                .frame("", new Matrix4f())
                .frame("body", bones.get("body").restFrame())
                .frame("body/head", new Matrix4f(bones.get("body/head").restFrame())
                        .rotateY((float) Math.toRadians(req.headYaw())))
                .build();
    }

    @Override
    public void drawBone(String path, PoseStack poses, VertexConsumer consumer, int light, int overlay, int color) {
        DonorBone bone = bones.get(path);
        if (bone != null) bone.cubes().forEach(c -> c.compile(poses.last(), consumer, light, overlay, color));
    }

    @Override public List<DonorRenderLayer> renderLayers(ResourceLocation v) { return layers; }
});
```

`DonorModelInstance` extends `AutoCloseable`; ReChimerify calls `close()` automatically on level unload, disconnect, or resource reload. For multi-layer rendering where specific bones should draw only on selected passes (such as glowing crystals, eyes, or masks), override the layer-aware default method `drawBone(DonorRenderLayer layer, String path, PoseStack poses, VertexConsumer consumer, int light, int overlay, int color)`.

#### Built-in GeckoLib 4 Soft-Compat

ReChimerify includes built-in optional client support for **GeckoLib 4 (`[4.7.5,)`, compiled against `4.7.5`, verified live on `4.9.6` via `-PwithGeckoLib=true`, NeoForge 1.21.1)** with zero runtime dependency when GeckoLib is absent and **zero GeckoLib imports in `api.client`**.

- **Resolution priority:** explicit `DonorVisuals.registerModelSource(modelId, ...)` always wins → built-in GeckoLib auto-detect (`GeoEntityRenderer` & `GeoReplacedEntityRenderer`) → vanilla `EntityModelSet`.
- **Works out of the box** when an add-on or datapack defines an `AnatomyProfile` for a GeckoLib mob (no custom `DonorModelSource` code needed):
  - `BakedGeoModel` bone tree built from each bone's immutable `BoneSnapshot` (with safe rotation reset to `(0, 0, 0)` when a bone snapshot is absent).
  - Box UV and Per-Face UV, `cube.rotation` + `cube.pivot`, `mirror`/`inflate`, and renderer `scaleWidth`/`scaleHeight`.
  - `GeoModel.getRenderType` base pass plus automatic `AutoGlowingGeoLayer` emissive pass.
  - Per-wearer actor state sync (including `attackAnim`/`swinging`/`hurtTime`/`hurtDuration` and per-level actor isolation) and `handleAnimations` / `setCustomAnimations` sampling (including dynamic `GeoBone.setHidden` / `isHidingChildren`) with full singleton `BakedGeoModel` rollback.
  - Automatic root-carrier `posY` normalization: during live animation sampling, vertical translation (`posY`) on any shared root-carrier bone chain whose subtree contains 100% of the model's cube-bearing bones is clamped back to rest `initialOffsetY` without altering `restPose()` or connectors, preventing levitation or ground sinking on GeckoLib models with root idle vertical offsets.
  - Pair with `DonorVisuals.register(modelId, customAdapter)` whenever a GeckoLib mob only needs custom `DonorRenderAdapter.prepareActor` / `syncPoseState` overrides (no custom `DonorModelSource` required), or attach additive passes via `DonorVisuals.registerLayerProvider(modelId, DonorLayerProvider)` and pose adjustments via `DonorVisuals.registerPoseDecorator(modelId, DonorPoseDecorator)`.
- **Decorating built-in models (recommended pattern):** when a mob needs custom non-`AutoGlowingGeoLayer` render layers or multi-layer skin/mask composition, register a `DonorModelSource` via `DonorVisuals.registerModelSource(modelId, ...)` and call `DonorVisuals.resolveFallbackModel(profile, variant, entityType)` inside it. `resolveFallbackModel` bypasses explicit `DonorVisuals` registrations to return the underlying built-in GeckoLib `DonorModelInstance` without recursion, allowing your decorator to wrap `renderLayers`/`samplePose`/`drawBone` and forward `close()`:

```java
DonorVisuals.registerModelSource(MASKED_MOB_ID, (profile, variant) -> {
    EntityType<?> type = BuiltInRegistries.ENTITY_TYPE.getOptional(MASKED_MOB_ID).orElse(null);
    DonorModelInstance base = type == null
            ? null
            : DonorVisuals.resolveFallbackModel(profile, variant, type).orElse(null);
    if (base == null) return null;

    DonorRenderLayer extraGlow = DonorRenderLayer.emissive(MASK_GLOW_TEX);
    return new DonorModelInstance() {
        @Override public Map<String, DonorBone> bones() { return base.bones(); }
        @Override public DonorPoseSnapshot restPose() { return base.restPose(); }
        @Override public DonorPoseSnapshot standingPose() { return base.standingPose(); }
        @Override public DonorPoseSnapshot samplePose(DonorPoseRequest req) { return base.samplePose(req); }
        @Override public void drawBone(String path, PoseStack poses, VertexConsumer vc, int light, int overlay, int color) {
            base.drawBone(path, poses, vc, light, overlay, color);
        }
        @Override public void drawBone(DonorRenderLayer layer, String path, PoseStack poses, VertexConsumer vc,
                                       int light, int overlay, int color) {
            if (layer.equals(extraGlow) && !"body/head".equals(path)) return;
            base.drawBone(layer, path, poses, vc, light, overlay, color);
        }
        @Override public List<DonorRenderLayer> renderLayers(ResourceLocation v) {
            var out = new ArrayList<>(base.renderLayers(v));
            out.add(extraGlow);
            return List.copyOf(out);
        }
        @Override public void close() { base.close(); }
    };
});
```

- **Full engine-agnostic resolution (smoke tests & geometry export without reflection):** call `DonorVisuals.resolveModel(profile, variant, entityType)` to run the full resolution chain (`DonorVisuals` explicit source → built-in fallbacks → `Optional.empty()` for vanilla `EntityModelSet`). Always close the returned instance with try-with-resources:

```java
DonorVisuals.resolveModel(profile, variant, entityType).ifPresent(instance -> {
    try (instance) {
        JsonObject baked = DonorGeometryExporter.bake(profile, instance);
        // Write baked JSON or assert bones, renderLayers, and samplePose in client smoke checks
    }
});
```

### 6.3 Pre-Baked Geometry Export (`DonorGeometryExporter`)

Both sides share pre-baked geometry JSON for hitboxes and connector volumes. Bake JSON on a dev client from either a vanilla `ModelPart` or a `DonorModelInstance`, then bundle it and load via `RaceForm.fromResource(...)`:

```java
JsonObject fromVanilla = DonorGeometryExporter.bake(profile, restModelPart, standingModelPart);
JsonObject fromCustom  = DonorGeometryExporter.bake(profile, customModelInstance);
```

### 6.4 UI Presentation Registries & `ClientChimeraView`

- **`RaceVisuals.register(raceId, new RaceVisuals.Presentation(icon, accentColor, badge))`** — customizes playable race cards on the race selection screen.
- **`SkillVisuals.register(skillId, new SkillVisuals.Presentation(icon, player -> hint, player -> readyHighlight))`** — supplies GUI icons, dynamic tooltips in the Skills tab and HUD, and an optional **`Predicate<Player> readyHighlight`** *(API v8; passing `null` normalizes to `player -> false`)* indicating when a signature skill's HUD slot should highlight as contextually ready (e.g., when a valid target is in range). The backward-compatible 2-argument constructor `new SkillVisuals.Presentation(icon, player -> hint)` remains supported and defaults `readyHighlight` to `player -> false`.
- **`AdaptationVisuals.register(adaptationId, new AdaptationVisuals.Presentation(icon, accentColor, player -> hint))`** — registers icons, frame accent colors, and hints in the DNA Library.
- **`ClientChimeraView`** — read-only client snapshot contract (`localPlayer()`, `subject(entity)`, `race(entity)`, `assembly(entity)`, `progression()`, `biomass()`, `biomassDrainPerSecond()`, `formPresets()`, `statusValue(entity, key)`, `milestones()`). External client add-ons read client-side state via `ChimeraApi.subject(entity)` and the `ChimeraApi` / `ChimeraForms` / `ChimeraSkills` facades, which transparently resolve from the active client session.

---

## 7. Companion Add-on Examples (`ReChimerify-Addons`)

Five reference add-ons maintained by the ReChimerify team and compiled strictly against the public API classifier (`net.gamev.rechimerify:rechimerify:<version>:api`, enforcing `checkApiOnly`, `checkClientSideIsolation`, and `checkCompatIsolation` via `jdeps`) live in the companion `ReChimerify-Addons` multi-project repository. Each is an **unofficial, fan-made compatibility add-on** with respect to the third-party mod it integrates, is **not affiliated with or endorsed by** the authors of [Mowzie's Mobs](https://www.curseforge.com/minecraft/mc-mods/mowzies-mobs), [L_Ender's Cataclysm](https://www.curseforge.com/minecraft/mc-mods/lendercataclysm), [Antarchy](https://www.curseforge.com/minecraft/mc-mods/antarchy), **Naturalist** (`Starfish Studios`), Origins-NeoForge, or NeoOrigins, and bundles no third-party assets or code:

- **`rechimerify-origins`** (`:addons:origins`, `modId = "rechimerify_origins"`): unofficial compatibility add-on providing a native Java `PowerType` bridge (`rechimerify_origins:chimera_race`) for **Origins-NeoForge** (`origins`) and **NeoOrigins** (`neoorigins`). Demonstrates `RaceSelectPromptEvent` coordination, transactional `ChimeraRaces.setPlayerRace`, and strict soft-compat package isolation.
- **`rechimerify-mowzies`** (`:addons:mowzies`, `modId = "rechimerify_mowzies"`): unofficial, fan-made compatibility add-on for **[Mowzie's Mobs](https://www.curseforge.com/minecraft/mc-mods/mowzies-mobs)** by BobMowzie et al. — full donor, organ ability, DNA skill, milestone, and hybrid client model integration (15 donors, 24 `RaceForm`s, 17 pre-baked geometry JSONs, 8 custom `OrganAbility`s, 9 DNA `Skill`s including 3 holdable skills, and 2 `LibraryMilestone`s). Demonstrates:
  - Native Mowzie's combat entities and projectiles (including holdable `Skill.isHoldable()` skills) plus `sonicBoom` / player-attributed non-melee damage respecting `ctx.canGrief()` (`rechimerifyGriefing`), verified by live flesh-drop and ranged-vs-melee `@GameTest`s.
  - Built-in GeckoLib 4 auto-detection paired with a thin `DonorRenderAdapter` (`MowzieGeckoRenderAdapter` + `MowzieActorSync`), a custom engine-agnostic `DonorModelSource` for LLibrary rigs (`MowzieLLibraryModelSource`), and the `DonorVisuals.resolveFallbackModel` decorator pattern (`UmvuthanaCompositeModelSource` / `UmvuthanaCompositeModelInstance` for 6 composite masks).
  - Reflection-free client smoke verification and geometry export (`MowziesDonorAuditor` calling `DonorVisuals.resolveModel` + `DonorGeometryExporter.bake`).
- **`rechimerify-cataclysm`** (`:addons:cataclysm`, `modId = "rechimerify_cataclysm"`): unofficial, fan-made compatibility add-on for **[L_Ender's Cataclysm](https://www.curseforge.com/minecraft/mc-mods/lendercataclysm)** by L_Ender (36 donors, 40 `RaceForm`s, 36 pre-baked geometry JSONs, 26 custom `OrganAbility`s, 18 DNA `Skill`s including 4 holdable skills, and 4 `LibraryMilestone`s). Demonstrates a custom `DonorModelSource` built for Lionfish API rigs paired with `DonorLayerProvider` for multi-layer and emissive rendering.
- **`rechimerify-antarchy`** (`:addons:antarchy`, `modId = "rechimerify_antarchy"`): unofficial, fan-made compatibility add-on for **[Antarchy](https://www.curseforge.com/minecraft/mc-mods/antarchy)** by CraisinLord et al. (52 donors, 75 `RaceForm`s including 4 `MYTHIC` titans, 48 pre-baked geometry JSONs, 51 custom `OrganAbility`s, 22 DNA `Skill`s including 7 holdable skills, and 5 `LibraryMilestone`s). Demonstrates built-in GeckoLib 4 auto-detection with root-carrier `posY` grounding normalization, `DonorLayerProvider` for emissive and enchanted-glint layers, and multi-variant / multi-phase donor forms.
- **`rechimerify-naturalist`** (`:addons:naturalist`, `modId = "rechimerify_naturalist"`, version `0.1.0`): unofficial, fan-made compatibility add-on for **Naturalist** by `Starfish Studios` (47 donors, 97 `RaceForm`s, 52 pre-baked geometry JSONs, 2 custom `OrganAbility`s while leveraging ReChimerify `0.6.8`'s built-in passives including `cactus_immunity`, `hunger_immunity`, `thorns_immunity`, `nocturnal_predator`, `aquatic_predator`, and `wall_climb`, 8 DNA `Skill`s including `UnlockCondition.AnyOf` on `tusk_sweep`, and 5 ecosystem `LibraryMilestone`s). Demonstrates floor-anchored uniform scaling (`0.9x` around `Y = 1.500` via `NaturalistScaledModelInstance`), explicit model-layer aliasing for sexual dimorphism (`NaturalistVanillaModelSource`), and `DonorLayerProvider` emissive layers (`NaturalistLayerProviders`).

---

## 8. License & Third-Party Add-on Policy

ReChimerify is released under a custom **All Rights Reserved** license — see [LICENSE](LICENSE) (also packaged as `META-INF/LICENSE` in all published JARs) for full terms. Third-party add-ons are explicitly permitted under the following rules:

- **Own License & Public API Only:** You may develop, distribute, and license independent add-ons compiling against the public API (`net.gamev.rechimerify.api.*` / `rechimerify-api-*.jar` / `rechimerify-*-api.jar`). Only the public API is supported; targeting internal packages, reflection, or mixins into ReChimerify is unsupported with no compatibility guarantees.
- **No Bundling or Redistribution:** Add-ons must require an installed copy of original ReChimerify and must never bundle, embed, redistribute, or commit ReChimerify JARs, classes, or assets to public Git repositories.
- **Attribution & Unofficial Status:** Clearly label your project as an unofficial/third-party add-on for ReChimerify, link to an official ReChimerify page, and do not impersonate ReChimerify or use its logo as your own.
- **Monetization:** Standard platform creator reward programs (**CurseForge Rewards** / **Modrinth Creator Monetization**) are allowed for compliant add-ons. Direct sales, paywalls, paid early access, and real-money trading (RMT) are prohibited.
