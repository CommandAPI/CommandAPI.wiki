To test the CommandAPI for Bukkit, we have a matrix of tests in `commandapi-platforms/commandapi-bukkit/commandapi-bukkit-test`.

## Testing matrix structure

The testing matrix structure is as follows:

```
commandapi-bukkit-test/
├── commandapi-bukkit-test-impl
├── commandapi-bukkit-test-impl-1.16.5
├── commandapi-bukkit-test-impl-1.17
├── commandapi-bukkit-test-impl-1.18
├── ...
├── commandapi-bukkit-test-tests
├── commandapi-bukkit-test-tests-1.16.5
├── commandapi-bukkit-test-tests-1.17
├── commandapi-bukkit-test-tests-1.18
├── ...
└── pom.xml
```

There are four primary components:
- `commandapi-bukkit-test-impl`. This is a collection of interfaces and templates for the `commandapi-bukkit-test-impl-a.b.c` modules
- `commandapi-bukkit-test-impl-a.b.c`. This is an implementation of `MockNMS`, the primary wrapper for `NMS` specific to Minecraft version `a.b.c`
- `commandapi-bukkit-test-tests`. This is a collection of tests to run
- `commandapi-bukkit-test-tests-a.b.c`. This is a collection of tests to run specific to Minecraft version `x.x.x` that would otherwise be unable to test in `commandapi-bukkit-test-tests`

## The order and profiles of running the test matrix

- `commandapi-bukkit-test-tests` should be built against the lowest version of Minecraft (1.13)
- `commandapi-bukkit-test-tests` should be run against all versions (1.13 - 1.19.3) using the various `Minecraft_a_b_c` profiles
- `commandapi-bukkit-test-tests-a.b.c` should _ONLY_ be run against version `a.b.c`
- `commandapi-bukkit-test-tests-a.b.c` and `commandapi-bukkit-test-tests-d.e.f` may have overlapping tests. This is fine and should be the only place in the repo with copy/pasta all over the place