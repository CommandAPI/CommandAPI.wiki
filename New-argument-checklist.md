# New argument checklist

Here's the list of things that have to be done when adding a new argument `MyArgument` to the CommandAPI:

- Add the relevant methods in NMS
- Add the relevant implementations of the argument in the relevant NMS implementations (e.g. NMS 1.13, NMS Common etc.)
- Add the argument to the annotation processor (with file name `AMyArgument.java`)
- Add the entry to the `CommandAPIArgumentType` enum
- Add Java examples for the documentation to `Examples.java`
- Add Kotlin examples for the documentation to `Examples.kt`
- Add the argument to the Kotlin DSL, both `CommandAPICommandDSL.kt` and `CommandTreeDSL.kt`
- Write the documentation for the argument