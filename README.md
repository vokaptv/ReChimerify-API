# ReChimerify API

Public compile-time Add-on API, Maven repository, and developer documentation for **ReChimerify**.

- **Minecraft:** `1.21.1` · **Loader:** NeoForge `21.1.x` (`[21.1.197,21.2)`) · **Java:** `21`
- **Mod Version:** `0.6.8` · **API Version:** `ChimeraApi.API_VERSION = 8`
- **Maven Repository:** `https://vokaptv.github.io/ReChimerify-API/maven` ([Repository Index](https://vokaptv.github.io/ReChimerify-API/))
- **Official Mod Page:** [CurseForge](https://www.curseforge.com/minecraft/mc-mods/rechimerify) (Project ID: `1839266`)
- **Community:** [Discord](https://discord.gg/SzxG8CK55)

> This repository publishes **only** the isolated public compile-time API (`net.gamev.rechimerify.api.*`), its `-sources.jar` for IDE Javadoc/navigation, and documentation for add-on and datapack creators. The ReChimerify mod itself is closed-source and distributed through [CurseForge](https://www.curseforge.com/minecraft/mc-mods/rechimerify).

---

## Quick Start

### 1. Gradle Setup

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
}
```

IntelliJ IDEA automatically attaches `rechimerify-api-0.6.8-sources.jar` alongside `rechimerify-api`, giving you full public API source code and Javadoc in the IDE.

### 2. Declare the Dependency (`META-INF/neoforge.mods.toml`)

```toml
[[dependencies.exampleaddon]]
modId = "rechimerify"
type = "required"
versionRange = "[0.6.8,0.7)"
ordering = "AFTER"
side = "BOTH"
```

### 3. Register Content & Read State

```java
import net.gamev.rechimerify.api.ChimeraApi;
import net.gamev.rechimerify.api.ChimeraRegistries;
import net.gamev.rechimerify.api.progression.DnaUnderstanding;
import net.gamev.rechimerify.api.progression.SpeciesClass;
import net.gamev.rechimerify.api.skill.Skill;
import net.gamev.rechimerify.api.skill.toolkit.DashSpec;
import net.gamev.rechimerify.api.subject.ChimeraSubject;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.entity.LivingEntity;
import net.neoforged.neoforge.registries.DeferredHolder;
import net.neoforged.neoforge.registries.DeferredRegister;

public final class ExampleSkills {
    public static final DeferredRegister<Skill> SKILLS =
            DeferredRegister.create(ChimeraRegistries.SKILLS, "exampleaddon");

    public static final DeferredHolder<Skill, Skill> TIDE_SURGE = SKILLS.register("tide_surge", id ->
            Skill.activeBuilder(id)
                    .rarity(SpeciesClass.RARE)
                    .dna(ResourceLocation.withDefaultNamespace("dolphin"), DnaUnderstanding.BASIC)
                    .useCost(12f)
                    .cooldown(80)
                    .onExecute(ctx -> ctx.toolkit()
                            .dash(DashSpec.forward(0.9, 0.15))
                            .execute(ctx.subject()))
                    .build());

    public static int inspectLibraryPoints(LivingEntity entity) {
        ChimeraSubject subject = ChimeraApi.subject(entity);
        ResourceLocation raceId = subject.race().id();
        return subject.race().isNull() ? 0 : subject.progression().points();
    }
}
```

---

## Documentation

| Document | Scope |
|---|---|
| [ADDON_API.md](ADDON_API.md) | Full Add-on Developer Guide (API v8): registries, `ChimeraModule` SPI, facades, 11 events, custom races, dedicated race signature skills, holdable active skills, `rechimerifyGriefing`, engine-agnostic client models, and 5 companion add-on examples |
| [DATAPACKS.md](DATAPACKS.md) | Reloadable datapack schemas (`rechimerify_traits`, `rechimerify_adaptations`, `rechimerify_milestones`), operator commands, GameRules, and configs |
| [LICENSE](LICENSE) | Full licensing terms and third-party add-on policy |

---

## License & Policy

ReChimerify is released under a custom **All Rights Reserved** license — see [LICENSE](LICENSE) (also bundled as `META-INF/LICENSE` inside published JARs) for full terms.

- **Third-Party Add-ons & Datapacks:** Permitted under your own license when compiling against the public API (`net.gamev.rechimerify.api.*`). Only the public API is supported.
- **Monetization:** Standard platform creator reward programs (**CurseForge Rewards** / **Modrinth Creator Monetization**) are allowed for compliant add-ons. Direct sales, paywalls, paid early access, and RMT are prohibited.
- **No Bundling:** Add-ons must require an installed copy of original ReChimerify and must never bundle, embed, or redistribute ReChimerify JARs, classes, or assets.
