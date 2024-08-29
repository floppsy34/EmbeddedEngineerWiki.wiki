Is how CMake structures and builds your project confusing to you? Don't worry, it is for me too! I learn best when I can see things, so let's generate a graph of our project structure using Graphviz! This will create an image (.png) of our project. If you have no clue what CMake is or what it's doing in the first place, I'd highly recommend you read this webpage as a primer _[Target-based build systems with CMake](https://enccs.github.io/cmake-workshop/targets/)_. 

### Step 1: Download Graphviz
Bash:
```
sudo apt install graphviz
```
Powershell (you need to run with **admin privileges** and have **Chocolatey** installed):
```
choco install graphviz
```
### Step 2: Build your CMake Project

This wiki entry does not cover generating your project you need to have successful generated a project `build` folder to continue to the next step. More specifically we'll need 2 files, the `CMakeCache.txt` in the `build` directory and the `CMakeLists.txt` of your application (the top-level one).

### Step 3: Generate a `.dot` file

`cd` into your `build` directory. and run the following command.
```
cmake -S <project_source_dir_relative_path> -B . --graphviz=dep.dot
```
The `<project_source_dir_relative_path>` is going to be wherever your `CMakeLists.txt` is located.

> NOTE: If you are trying to build a dependency tree for a Zephyr RTOS project (the motivation for me to write this wiki entry) the source directory is your APPLICATION directory. Example: If you are building Zephyr's in-built **blinky** sample it would be `<your_relative_pc_path>/zephyr_project/zephyr/samples/basic/blinky`.

Depending on how complex your project is you could have many `.dot` files. Don't worry that's expected :)

### Step 4: Generate the Image
Now all you need to do is run to generate a `.png` of your entire project. 
```
dot -Tpng dep.dot > <whatever_name_you_want>.png
```
It will appear in your `build` directory. Yay!

If your project is massive (like a zephyr project _cough_, _cough_) you can replace the `dep.dot` file in the command with any of the other `.dot` files you've generated to model smaller parts of your project build! 

Make sure to change `<whatever_name_you_want>` to something different each time so you don't overwrite the images you are making with the new ones.

If you want to generate `.png` files of all the `.dot` files in the `build` directory, run this in bash:
```
 for f in dep.dot*; do
    if [ -f "$f" ]; then
        output_file="${f}.png"
        dot -Tpng "$f" -o "$output_file"
    fi
done
```
Or this in Powershell:
```
Get-ChildItem dep.dot* | ForEach-Object {
    $outputFile = "$($_.FullName).png"
    dot -Tpng $_.FullName -o $outputFile
}
```

### Errors I ran into during this project:
```
CMake Error: The current CMakeCache.txt directory /mnt/c/.../build/CMakeCache.txt is different than the directory c:/.../build where CMakeCache.txt was created. This may result in binaries being created in the wrong place. If you are not sure, reedit the CMakeCache.txt
```
I was trying to work cross-platform by using Graphviz in WSL but my (Zephyr) project was built in the windows system! My computer thinks there is mismatch in paths due to working in WSL. `/mnt/c/` vs `c:/`. 

Although this is technically the same path (they both point to C drive), CMake sees the difference in text and interprets it as a difference in path. The best way to resolve this is to not work cross-platform and run the commands in the file system the project was built in. In my case, this is Windows so I should use Powershell, not the WSL command line.

```
PS C:\...\build> cmake --graphviz=dep.dot   
CMake Warning:
  No source or binary directory provided.  Both will be assumed to be the
  same as the current working directory, but note that this warning will
  become a fatal error in future CMake releases.


CMake Error: The source directory "C:/.../build" does not appear to contain CMakeLists.txt.
Specify --help for usage, or press the help button on the CMake GUI.
```
This means you are not using the correct `CMakeLists.txt`, that's why I made the specific note about the Zephyr RTOS application source directory above. If in doubt (and your project is not too large), try different `CMakeLists.txt` files in your project, you'll find the correct one eventually.
 