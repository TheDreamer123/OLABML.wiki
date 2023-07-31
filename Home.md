# BEFORE ANYTHING ELSE!!!
**This library was designed *specifically* for Fabric. I did my best and try adding compatibility with Quilt but I do not guarantee it will work!!!** 

# So you decided to mod Mincraft with Brainfuck... Very well then...
**I would ask why, but whatever, let me cover the basics:**

**The first thing you must know about this library is that it adds 2 special commands:**
* **`//` and `c`**
* **`//` when you use this command, the compiler will not read anything after it. In essence a better way to comment.**

* **`c` this command is used to clear the entire array efficiently. Code using this library can get really really *REALLY* big. And most parsers, including the one I used, can't handle big code. Use this command if your game takes too long to load. It clears the entire array at once so all cells will go back to zero!**

**Next, you must know how the library loads your scripts and makes magic with them!**

# How the library runs code
**It's quite simple, actually. It compiles your code into a string, reads the compiled string and uses that to create your stuff.**

**All executed lines have to end with a semicolon!**

**And the commands are *NOT* case-sensitive! You can write your code like nAmE and the library will understand!**

# How do I get my Brainfuck code to run in development?
**Ah! A very good question! The library detects if you're in developer mode, if it does, it'll look for a `brainfuck-src` in your `resources` folder.**

**Simply paste your scripts inside this folder. No need for further setup, download the jar, put it inside the mods folder, create a `brainfuck-src` folder on your `resources` folder, place all your scripts there and build the jar like normal.**

# Tip
**It would be best if you used the `c` command every time you write a new instruction.**