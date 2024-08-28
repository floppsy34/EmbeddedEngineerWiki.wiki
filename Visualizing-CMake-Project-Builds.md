Is how CMake structures and builds your project confusing to you? Don't worry, it is for me too! I learn best when I can see things, so let's generate a graph of our project structure using Graphviz! This will create an image (.png) of our project. If you have no clue what CMake is or what it's doing in the first place, I'd highly recommend you read this webpage as a primer _[Target-based build systems with CMake](https://enccs.github.io/cmake-workshop/targets/)_. 

### Step 1: Download Graphviz
Bash
```bash
sudo apt install graphviz
```
Powershell (you need to run with **admin privileges** and have **Chocolatey** installed)
```
choco install graphviz
```
