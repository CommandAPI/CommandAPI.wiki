The CommandAPI for Bukkit is a subproject that targets Bukkit, Spigot and Paper Minecraft platforms. This project is currently the largest and most complex project, but generally follows this structure:

```
commandapi-core
commandapi-platforms
└── commandapi-bukkit
    ├── commandapi-bukkit-core
    ├── commandapi-bukkit-kotlin
    ├── commandapi-bukkit-nms
    │   ├── commandapi-bukkit-1.15
    │   ├── commandapi-bukkit-1.16.1
    │   ├── commandapi-bukkit-1.16.2
    │   ├── commandapi-bukkit-1.16.4
    │   ├── commandapi-bukkit-1.16.5
    │   ├── commandapi-bukkit-1.17
    │   ├── commandapi-bukkit-1.17-common
    │   ├── commandapi-bukkit-1.17.1
    │   ├── commandapi-bukkit-1.18
    │   ├── commandapi-bukkit-1.18.2
    │   ├── commandapi-bukkit-1.19
    │   ├── commandapi-bukkit-1.19-common
    │   ├── commandapi-bukkit-1.19.1
    │   ├── commandapi-bukkit-1.19.3
    │   ├── commandapi-bukkit-nms-common
    │   └── commandapi-bukkit-nms-dependency
    ├── commandapi-bukkit-plugin
    ├── commandapi-bukkit-shade
    ├── commandapi-bukkit-test
    │   ├── commandapi-bukkit-kotlin-test
    │   ├── commandapi-bukkit-test-impl
    │   ├── commandapi-bukkit-test-impl-1.13
    │   ├── commandapi-bukkit-test-impl-1.16.5
    │   ├── commandapi-bukkit-test-impl-1.17
    │   ├── commandapi-bukkit-test-impl-1.18
    │   ├── commandapi-bukkit-test-impl-1.19.2
    │   ├── commandapi-bukkit-test-tests
    │   └── commandapi-bukkit-test-tests-1.18
    └── commandapi-bukkit-vh
```

## Project structure

The project structure is as follows:

### [commandapi-bukkit-core](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-core)

CommandAPI bukkit core represents the main implementation of the CommandAPI for Bukkit/Spigot/Paper. This primarily implements [commandapi-core](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-core), an even more general implementation of the CommandAPI that can be adapted to any platform that uses Brigadier.

### [commandapi-bukkit-kotlin](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-kotlin)

CommandAPI bukkit kotlin includes the Kotlin DSL for the CommandAPI. This is a separate module which is not packaged with the CommandAPI plugin or shaded version of the CommandAPI, but can be included standalone to allow developers to write CommandAPI commands using a Kotlin DSL syntax.

### [commandapi-bukkit-nms](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-nms)

CommandAPI bukkit NMS contains all of the NMS (`net.minecraft.server`) specific code for each Minecraft version. Some of these projects use inheritance to reduce code duplication where necessary.

### [commandapi-bukkit-plugin](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-plugin)

Commandapi bukkit plugin is the Bukkit/Spigot/Paper plugin that lets users use the CommandAPI standalone (without shading it). This is also the project that is published to [Spigot](https://www.spigotmc.org/resources/api-commandapi-1-13-1-19-3.62353/) and [Modrinth](https://modrinth.com/plugin/commandapi).

This submodule contains code specific to the plugin command converter which can be used in the CommandAPI's `config.yml` file, as well as a standard plugin implementation of `JavaPlugin`.

### [commandapi-bukkit-shade](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-shade)

This submodule is a packaged version of all of the relevant dependencies required to use the CommandAPI. This compiles together `commandapi-core`, `commandapi-bukkit-core`, `commandapi-bukkit-nms` and `commandapi-bukkit-vh`

### [commandapi-bukkit-test](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-test)

This submodule contains unit and integration tests of the CommandAPI for Bukkit. This uses a combination of [Mockito](https://site.mockito.org/), to mock NMS classes (such as `MinecraftServer`) and [MockBukkit](https://github.com/MockBukkit/MockBukkit) to mock various Minecraft versions. This lets us test the CommandAPI across all supported versions of Minecraft!

Tests from `commandapi-bukkit-test` are also passed through to a code coverage tool to ensure the CommandAPI is well tested.

### [commandapi-bukkit-vh](https://github.com/JorelAli/CommandAPI/tree/dev/dev/commandapi-platforms/commandapi-bukkit/commandapi-bukkit-vh)

This submodule links all of the NMS implementations together with a switch, to let the CommandAPI figure out which NMS version to load at runtime. This is used in `commandapi-bukkit-shade` and `commandapi-bukkit-plugin`.