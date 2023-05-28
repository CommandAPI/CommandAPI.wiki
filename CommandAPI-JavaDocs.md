The CommandAPI JavaDocs are manually generated using Doxygen. Doxygen is a documentation generator for C++, which also has some support for Java as well (and a cleaner, more modern interface with support for inheritance diagrams (amongst other features). Doxygen can be downloaded [here](https://www.doxygen.nl/download.html#srcbin)

## Why Doxygen instead of JavaDocs?

I chose to use Doxygen over JavaDocs because Bukkit's original JavaDocs were also generated using Doxygen and I preferred the UI to the standard JavaDocs UI. Additionally:

- Doxygen has inheritance diagrams:

  <img width="789" alt="image" src="https://user-images.githubusercontent.com/4613171/220895985-b98e5424-400d-45ee-943d-abdfc1bd69d7.png">

- Doxygen shows the JavaDocs for inherited methods without requiring you to navigate to the relevant inherited class/interface to view its method descriptions:

  <img width="789" alt="image" src="https://user-images.githubusercontent.com/4613171/220896243-ff2e5056-cacc-448d-8d48-1c437c6ccd4e.png">

- Doxygen makes it easy to pull in other projects into the documentation:

  <img width="778" alt="image" src="https://user-images.githubusercontent.com/4613171/220896833-9ef66762-833d-4a33-95e5-d67a9f09cae0.png">

## Known issues

Java classes with generics that extend other classes aren't properly generated in Doxygen. For example:

```java
public class MyClass<T extends List<String>> {
  public String someField;
}
```

This is currently a known issue on Dogyxen (see [here](https://github.com/doxygen/doxygen/issues/8495)) and development was done to rectify this (see [here](https://github.com/doxygen/doxygen/pull/8534)), but at the time of writing (Feb 2023) no further progress has been done on this issue.

This issue can be circumvented using Doxygen's [`\cond` preprocessor command](https://www.doxygen.nl/manual/commands.html#cmdcond). By applying a `@cond` comment followed by a label, then a subsequent `@endcond` comment around generics, this issue can be avoided. An example of this can be found in e6f77968b97133d3739936abdd90fa58e1530b4e.

For example, if you take this class parameterized with generics `T` and `U`, and the `U` generic extends another class, this will cause Doxygen to skip all methods declared in `MyClass`:

```java
public class MyClass<T, U extends SomeOtherClass<T>> {
  ...
}
```

You can fix this by adding the relevant `\cond` guards. By default, the CommandAPI uses the label `DOX`:

```java
public class MyClass<T, U
/// @cond DOX
extends SomeOtherClass<T>
/// @endcond
> {
  ...
}
```

## Brigadier JavaDocs

As the CommandAPI heavily depends on [Mojang/brigadier](https://github.com/Mojang/brigadier), the CommandAPI's JavaDocs also includes Brigadier's JavaDocs. JavaDocs for Brigadier were kindly written by [I-Al-Istannen](https://github.com/I-Al-Istannen) because the main Brigadier repository doesn't have any of their own JavaDocs.

JorelAli currently hosts a fork of [Mojang/brigadier](https://github.com/Mojang/brigadier) which is up-to-date, and incorporates the changes from [I-Al-Istannen/brigadier](https://github.com/I-Al-Istannen/brigadier) which is compatible with Doxygen (it has the `@cond DOX` guards). The fork can be found a [JorelAli/brigadier-with-javadocs](https://github.com/JorelAli/brigadier-with-javadocs).

## Building the JavaDocs

- If necessary, edit the global `Doxyfile` to have the correct paths. There are some directories which don't have generated documentation (primarily the NMS ones) which are specified in `EXCLUDE`.

- Get JorelAli's fork of Brigadier:

  - Clone the fork with the following command:

    ```sh
    git clone https://github.com/JorelAli/brigadier-with-javadocs
    ```

  - Ensure the directory is in the right place relative to the CommandAPI project (See `Doxyfile` `INPUT` value, by default we assume it's in the directory above the CommandAPI's main directory):

    ```
    .
    ├── CommandAPI
    │   └── ...
    └── brigadier-with-javadocs
        └── ...
    ```

- Run Doxygen (e.g. via the graphical Doxywizard application, or otherwise). To use the graphical Doxywizard application (this is what I use):
  - Download Doxygen from the [Doxygen: Downloads](https://www.doxygen.nl/download.html#srcbin) page. On Windows, this is under "A binary distribution for Windows. All 64bit versions of Windows are supported". For other operating systems, they'll be under "Sources and Binaries"
  - Run Doxygen's GUI (Doxywizard), then go to `File > Open...` and open the `Doxyfile` in the root of the CommandAPI repo
  - Go to the `Run` tab (next to `Wizard` and `Expert`)
  - Press the `Run doxygen` button:
    
    <img width="500" alt="image" src="https://github.com/JorelAli/CommandAPI/assets/4613171/23c9c82f-bcb8-444e-a7c1-8e25482b1b36">
