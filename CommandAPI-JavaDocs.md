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

## Brigadier JavaDocs

As the CommandAPI heavily depends on [Brigadier](https://github.com/Mojang/brigadier), the CommandAPI's JavaDocs also includes Brigadier's JavaDocs. JavaDocs for Brigadier were kindly written by [I-Al-Instannen](https://github.com/I-Al-Istannen) because the main Brigadier repository doesn't have any of their own JavaDocs.

## Building the JavaDocs

- If necessary, edit the global `Doxyfile` to have the correct paths. There are some directories which don't have generated documentation (primarily the NMS ones) which are specified in `EXCLUDE`.

- Get I-Al-Istannen's fork of Brigadier:

  - Clone the fork with the following command:

    ```sh
    git clone https://github.com/I-Al-Istannen/brigadier.git I-Al-Istannen/brigadier
    ```

  - Go to the `docs` checkout using the following command:

    ```sh
    git checkout docs
    ```

  - Ensure the directory is in the right place relative to the CommandAPI project (See `Doxyfile` `INPUT` value, by default we assume it's in the directory above the CommandAPI's main directory)

- Run Doxygen (e.g. via the graphical Doxywizard application)