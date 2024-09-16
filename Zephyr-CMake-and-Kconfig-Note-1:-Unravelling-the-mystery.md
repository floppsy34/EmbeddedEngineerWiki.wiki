So, this is mainly a note for me as I'm currently working through the weeds of detangling code dependencies in a Zephyr RTOS architecture. As Zephyr employs both **Kconfig** and **CMake** (and devicetree but let's not talk about that right now) to build a Zephyr project, it is *bloody difficult* to understand how they work together. 

Zephyr does have documentation about their implementation of these build systems, but I don't find it too helpful in practice. Thus, this note was born. Please refer to my other notes on how these build systems work individually. This note only refers to how these systems **work together**.

1. Zephyr uses a wrapper API to implement CMake, this API exists in `zephyr/cmake/modules/extensions.cmake`. All Zephyr CMake commands are just vanilla CMake commands strung together with some predefined inputs abstracted away from the programmer.

2. Zephyr implements a CMake INTERFACE library called `zephyr_interface`. All CMake libraries created with the `zephyr_library()` command interface with `zephyr_interface`.

3. When including files, you have two options: `zephyr_library_include_directories` and `zephyr_include_directories`.  `zephyr_library_include_directories` will only include your files **privately**, making them only accessible to your library. `zephyr_include_directories` will pass your include files to the `zephyr_interface` which will funnel them to the **global include path** and therefore **will make them available anywhere in your zephyr workspace**. In general, the addition of `library` in a command will result in the _PRIVATE_ instead of the _INTERFACE_ keyword being used.

**Use this knowledge wisely, this feature of the CMake build system is both powerful and painful and will be the source of _mystery includes_ and other project build shenanigans in your code!**

4. Kconfig basically works as a way to **conditionally include** CMake modules or libraries into the project build via enabling them in the `prj.conf`. Kconfigs are parsed into the CMake system and given the prefix `CONFIG_` and are usually used to wrap up library code in `if` statements. Kconfigs are defined in `Kconfig` or `Kconfig.something` files, these files define a hierarchy of dependencies and are always linked back (_directly or indirectly_) to the root `zephyr/Kconfig` file. These Kconfigs also have access to the _root_ (notice how I didn't say _top_!) `zephyr/CmakeLists.txt` because both root files exist in the same directory.

If this is a bit confusing this is the take away...

If you create a library using `zephyr_library()` in any folder in the zephyr workspace, as long as you create a `zephyr/Kconfig` that sources the root `zephyr/Kconfig` and a `zephyr/module.yml` in that folder. You can conditionally add library code into your build by enabling your Kconfig in the `proj.conf` and any properties given to the `zephyr_interface` will be **globally available** to the entire zephyr workspace.



